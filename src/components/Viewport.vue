<script setup lang="ts">
// ============================================================
// 第一步：导入依赖
// ============================================================
import { ref, onMounted } from "vue"
// Cornerstone3D 核心库：RenderingEngine（渲染引擎管理所有视口）、Enums（枚举常量）、volumeLoader（3D体积加载器）
import {
  RenderingEngine,
  Enums,
  type Types,
  volumeLoader,
  init as csRenderInit,          // 核心库初始化
} from "@cornerstonejs/core"
// Cornerstone3D 工具库：提供鼠标交互功能（缩放、平移、窗宽窗位调节等）
import { 
  init as csToolsInit,
  addTool,
  WindowLevelTool,
  ToolGroupManager,
  Enums as ToolsEnums
} from '@cornerstonejs/tools';
// DICOM 图片加载器：wadors 用于从 DICOMweb 服务器通过 WADO-RS 协议加载数据
import { init as dicomImageLoaderInit, wadors } from '@cornerstonejs/dicom-image-loader';
// dicomweb-client 第三方库：封装了 DICOMweb REST API 的调用（QIDO-RS、WADO-RS 等）
import { api } from 'dicomweb-client';

// ============================================================
// 第二步：类型定义
// ============================================================

// DICOM 数据层级：Study（检查）→ Series（序列）→ Instance（单张影像）
// UID = 全局唯一标识符，用来精确定位某一次检查、某个序列、某张图
interface ImageMetadataParams {
  StudyInstanceUID: string;           // 检查的唯一标识符
  SeriesInstanceUID: string;          // 序列的唯一标识符
  SOPInstanceUID?: string | null;     // 单张影像的 UID（可选，如果不传则从元数据中自动提取）
  wadoRsRoot: string;                 // DICOMweb 服务器的根 URL
  client?: api.DICOMwebClient | null; // 可复用的 DICOMweb 客户端实例
}

// DICOM 元数据的结构：每个标签（如 "00080018"）下面都有一个 Value 数组
type InstanceMetadata = {
  [key: string]: {
    Value: string[];
  };
};

// WADO-RS 元数据的通用结构（键值对，值类型不固定）
type WADORSMetaData = {
  [key: string]: any;
};

// ============================================================
// 第三步：创建 Vue 响应式引用
// ============================================================

// 指向模板中 <div> 的 DOM 元素引用，后续 Cornerstone 渲染引擎会在这个 div 里创建 Canvas 来绘制影像
const elementRef = ref<HTMLDivElement | null>(null)
// 防重入标记：防止 setup() 在初始化过程中被重复调用
const running = ref(false)

// ============================================================
// 第四步：核心函数 — 从远程 DICOMweb 服务器获取影像元数据并缓存
// ============================================================
async function createImageIdsAndCacheMetaData({
  StudyInstanceUID,
  SeriesInstanceUID,
  SOPInstanceUID = null,
  wadoRsRoot,
  client = null,
}: ImageMetadataParams) {
  // DICOM 标签（Tag）：每个数据字段在 DICOM 标准中都有一个 8 位十六进制标签号
  const SOP_INSTANCE_UID = "00080018"   // 标签：SOP 实例 UID（单张影像的唯一标识）
  const SERIES_INSTANCE_UID = "0020000E" // 标签：序列实例 UID（序列的唯一标识）

  // 构建搜索参数：告诉服务器"我要找这个检查下面的这个序列"
  const studySearchOptions = {
    studyInstanceUID: StudyInstanceUID,
    seriesInstanceUID: SeriesInstanceUID,
  }

  // 创建 DICOMweb 客户端：如果调用者传了已有的就用，否则新建一个
  // singlepart: true = 使用单部分响应模式（Binary 直接返回，不用 multipart/related）
  const dicomClient: api.DICOMwebClient =
    client ??
    new api.DICOMwebClient({ url: wadoRsRoot, singlepart: true })

  // 调用 DICOMweb 的 WADO-RS 协议，向服务器请求某个序列下所有影像实例的元数据
  // 注意：这里获取的是元数据（标签信息），不是像素数据，体积很小
  const instances = await dicomClient.retrieveSeriesMetadata(
    studySearchOptions as Parameters<api.DICOMwebClient["retrieveSeriesMetadata"]>[0]
  );

  // 遍历每个实例，构建 imageId（Cornerstone 用 imageId 作为 URI 来识别和加载影像）
  const imageIds = instances.map((instanceMetaData: any) => {
    // 从元数据中提取 Series UID
    const seriesUID = instanceMetaData[SERIES_INSTANCE_UID]?.Value?.[0]
    if (!seriesUID) {
      throw new Error('Series Instance UID not found in metadata')
    }

    // 从元数据中提取 SOP Instance UID
    const sopUID = instanceMetaData[SOP_INSTANCE_UID]?.Value?.[0]
    if (!sopUID && !SOPInstanceUID) {
      throw new Error('SOP Instance UID not found in metadata')
    }

    // 优先使用外部传入的 SOPInstanceUID，否则使用元数据中提取的
    const SOPInstanceUIDToUse = SOPInstanceUID || sopUID

    // 拼接 imageId，格式为：
    // "wadors:https://服务器地址/studies/检查UID/series/序列UID/instances/实例UID/frames/1"
    // 前缀 "wadors:" 告诉 Cornerstone 使用 WADO-RS 协议加载
    // 结尾 "/frames/1" 表示多帧影像的第一帧
    const prefix = "wadors:"
    const imageId =
      prefix +
      wadoRsRoot +
      "/studies/" +
      StudyInstanceUID +
      "/series/" +
      seriesUID +
      "/instances/" +
      SOPInstanceUIDToUse +
      "/frames/1"

    // 【关键步骤】把元数据注入 wadors 的内存缓存
    // 没有这一步，后续加载像素数据时就拿不到窗宽窗位、像素间距等关键信息
    wadors.metaDataManager.add(
      imageId,
      instanceMetaData as WADORSMetaData
    )
    return imageId
  })

  // 返回所有 imageId，供后续体积加载使用
  return imageIds
}

// ============================================================
// 第五步：初始化与渲染的主流程
// ============================================================
const setup = async () => {
  // 防重入：如果已经在初始化中，直接返回，避免重复创建渲染引擎
  if (running.value) {
    return
  }
  running.value = true

  // --- 5.1 初始化三个 Cornerstone 库 ---
  csRenderInit()       // 初始化核心渲染库（注册 WebGL 着色器、设置内部状态）
  csToolsInit()        // 初始化交互工具库（注册鼠标/键盘事件处理器）
  addTool(WindowLevelTool) // 把窗宽窗位工具注册到全局工具库
  dicomImageLoaderInit({ maxWebWorkers: 1 })  // 初始化 DICOM 图片加载器（创建 Web Worker 用于后台解码）

  const toolGroupId = 'myToolGroup'
  const toolGroup = ToolGroupManager.createToolGroup(toolGroupId)

  toolGroup.addTool(WindowLevelTool.toolName)
  toolGroup.setToolActive(WindowLevelTool.toolName, {
    bindings: [{ mouseButton: ToolsEnums.MouseBindings.Primary }]  // Primary = 左键
  })



  // --- 5.2 获取影像 ID（这里是 Cornerstone 官方提供的公开演示数据）---
  const imageIds = await createImageIdsAndCacheMetaData({
    StudyInstanceUID:
      "2.16.840.1.114362.1.11972228.22789312658.616067305.306.2",
    SeriesInstanceUID:
      "2.16.840.1.114362.1.11972228.22789312658.616067305.306.3",
    wadoRsRoot: "https://d14fa38qiwhyfd.cloudfront.net/dicomweb",
  })

  // --- 5.3 创建渲染引擎并启用视口 ---
  const renderingEngineId = "myRenderingEngine"
  // 渲染引擎：管理所有视口的渲染循环、WebGL 上下文分配
  const renderingEngine = new RenderingEngine(renderingEngineId)
  const viewportId = "CT_STACK"

  // 视口配置
  const viewportInput = {
    viewportId,
    type: Enums.ViewportType.ORTHOGRAPHIC,   // 正交投影（医学影像用正交，不需要透视效果）
    element: elementRef.value as HTMLDivElement,  // 渲染目标 DOM 元素，引擎会在上面创建 <canvas>
    defaultOptions: {
      orientation: Enums.OrientationAxis.SAGITTAL,  // 默认显示矢状面（从侧面看人体的前后方向切片）
    },
  }

  toolGroup.addViewport(viewportId, renderingEngineId)

  // 在指定的 DOM 元素上启用渲染（创建 WebGL 上下文、绑定渲染循环）
  renderingEngine.enableElement(viewportInput)

  // --- 5.4 获取视口实例 ---
  const viewport = renderingEngine.getViewport(
    viewportId
  ) as Types.IVolumeViewport

  // --- 5.5 创建并加载 3D 体积 ---
  const volumeId = "streamingImageVolume"
  // 创建体积对象：传入该体积包含的所有 imageId
  // Cornerstone 会根据 imageId 列表构建 3D 空间索引
  const volume = await volumeLoader.createAndCacheVolume(volumeId, {
    imageIds,
  })

  // 开始流式加载像素数据（异步请求每张影像的实际像素，通过 WADO-RS frames 端点）
  volume.load()

  // --- 5.6 将体积绑定到视口并渲染 ---
  // 把体积数据关联到视口上（一个视口可以显示多个体积的叠加/融合）
  viewport.setVolumes([{ volumeId }])

  // 执行首次渲染：把 3D 体积数据投影到 2D 屏幕上
  viewport.render()
}

// ============================================================
// 第六步：Vue 生命周期 — 组件挂载到 DOM 后执行初始化
// 必须在 onMounted 中执行，因为 Cornerstone 需要真实的 DOM 元素
// ============================================================
onMounted(() => {
  setup()
})
</script>

<template>
  <!--
    渲染容器：Cornerstone 渲染引擎会在这个 div 内部创建 <canvas> 元素
    固定 512×512 像素，黑色背景（医学影像通常用黑背景）
  -->
  <div
    ref="elementRef"
    style="width: 512px; height: 512px; background-color: #000"
  ></div>
</template>
