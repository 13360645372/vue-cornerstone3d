<template>
  <div>
    <!-- 文件夹选择按钮：webkitdirectory 允许选择整个文件夹 -->
    <input
      type="file"
      webkitdirectory
      @change="handleFolderSelect"
    />

    <!-- 切片导航：显示当前第几张 / 共几张 -->
    <div v-if="imageIds.length > 0">
      切片: {{ currentSlice + 1 }} / {{ imageIds.length }}
    </div>

    <!-- 渲染容器，Cornerstone 会在这里创建 Canvas -->
    <div
      ref="elementRef"
      style="width: 512px; height: 512px; background-color: #000"
    ></div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from "vue"
import {
  Enums,
  type Types,
  init as csRenderInit,
  RenderingEngine,
  utilities,               // 内置工具函数：scroll() 用于手动驱动切片切换
} from "@cornerstonejs/core"
import {
  init as csToolsInit,
  addTool,
  StackScrollTool,        // 切片滚动工具：鼠标滚轮切换切片
  WindowLevelTool,        // 窗宽窗位工具：左键拖动调节曝光（亮度/对比度）
  ToolGroupManager,
  Enums as ToolsEnums,
} from "@cornerstonejs/tools"
import {
  init as dicomImageLoaderInit,
} from "@cornerstonejs/dicom-image-loader"
import dicomParser from "dicom-parser"  // 用于从本地文件二进制中解析 DICOM 标签

// 全局标记：防止在不同页面间切换时重复初始化 Cornerstone 库
let csInitialized = false
let toolsInitialized = false
let dicomLoaderInitialized = false

const elementRef = ref<HTMLDivElement | null>(null)
const imageIds = ref<string[]>([])       // 存放所有切片的 imageId
const currentSlice = ref(0)              // 当前显示的切片索引
let renderingEngine: RenderingEngine | null = null
let toolGroup: ReturnType<typeof ToolGroupManager.createToolGroup> | null = null


async function handleFolderSelect(event: Event) {
  const files = (event.target as HTMLInputElement).files
  if (!files || files.length === 0) return

  // 从文件夹中筛选 .dcm 文件（文件夹可能包含非 DICOM 文件）
  const dcmFiles = Array.from(files).filter((f) =>
    f.name.toLowerCase().endsWith(".dcm")
  )
  if (dcmFiles.length === 0) return

  const fileMeta: Array<{ imageId: string; instanceNumber: number }> = []

  for (let i = 0; i < dcmFiles.length; i++) {
    const file = dcmFiles[i]

    // ① 用 FileReader 把文件读成 ArrayBuffer
    const buffer = await new Promise<ArrayBuffer>((resolve, reject) => {
      const reader = new FileReader()
      reader.onload = () => resolve(reader.result as ArrayBuffer)
      reader.onerror = reject
      reader.readAsArrayBuffer(file)   // 以二进制形式读取
    })

    // ② 用 dicom-parser 解析 DICOM 标签
    const dataSet = dicomParser.parseDicom(new Uint8Array(buffer))

    // ③ 提取 InstanceNumber（用于排序切片顺序）
    //    标签 0020,0013 = Instance Number，决定了这张图在序列中排第几个
    const instanceNumber = dataSet.string("x00200013")

    // ④ 创建 Blob URL 作为 imageId
    const blob = new Blob([buffer], { type: "application/dicom" })
    const url = URL.createObjectURL(blob)      // 生成临时 URL
    const imageId = `wadouri:${url}`           // 拼接 wadouri: 格式的 imageId

    fileMeta.push({
      imageId,
      instanceNumber: parseInt(instanceNumber) || i,
    })
  }

  // ⑤ 按 InstanceNumber 排序（从小到大）
  fileMeta.sort((a, b) => a.instanceNumber - b.instanceNumber)
  imageIds.value = fileMeta.map((m) => m.imageId)

  // ⑥ 切片列表准备好后，加载到视口中
  await loadImages()
}

async function initViewport() {
  // 只初始化一次，防止在不同页面间切换时报 "already registered" 错误
  if (!csInitialized) {
    csRenderInit()
    csInitialized = true
  }
  if (!toolsInitialized) {
    csToolsInit()
    toolsInitialized = true
  }
  if (!dicomLoaderInitialized) {
    dicomImageLoaderInit({ maxWebWorkers: 1 })
    dicomLoaderInitialized = true
  }

  renderingEngine = new RenderingEngine("folderEngine")

  const viewportInput = {
    viewportId: "FOLDER_STACK",
    type: Enums.ViewportType.STACK,    // ← 注意：用 STACK，不是 ORTHOGRAPHIC
    element: elementRef.value as HTMLDivElement,
    defaultOptions: {
      background: [0, 0, 0] as [number, number, number],
    },
  }

  renderingEngine.enableElement(viewportInput)

  // 如果旧工具组已存在（页面切换后残留），先销毁再重建
  const existingToolGroup = ToolGroupManager.getToolGroup("folderToolGroup")
  if (existingToolGroup) {
    ToolGroupManager.destroyToolGroup("folderToolGroup")
  }
  addTool(StackScrollTool)
  addTool(WindowLevelTool)
  toolGroup = ToolGroupManager.createToolGroup("folderToolGroup")
  toolGroup.addTool(StackScrollTool.toolName)
  toolGroup.addTool(WindowLevelTool.toolName)
  toolGroup.addViewport("FOLDER_STACK", "folderEngine")
}

async function loadImages() {
  const viewport = renderingEngine!.getViewport("FOLDER_STACK") as Types.IStackViewport

  // 把整个 imageId 列表一次性设置到 StackViewport 中
  await viewport.setStack(imageIds.value)

  // 渲染第一张
  viewport.render()
  currentSlice.value = 0

  // 切片加载完毕后，激活交互工具：
  // 左键拖动 → 窗宽窗位调节（曝光：水平拖动改窗宽/对比度，垂直拖动改窗位/亮度）
  toolGroup!.setToolActive(WindowLevelTool.toolName, {
    bindings: [{ mouseButton: ToolsEnums.MouseBindings.Primary }],
  })

  // 手动监听滚轮事件，调用 core 内置的 utilities.scroll() 驱动切片切换
  // 这样不需要给 StackScrollTool 绑定任何鼠标按键，彻底避免按键拖动行为
  viewport.element!.addEventListener('wheel', (e: WheelEvent) => {
    e.preventDefault()
    e.stopPropagation()
    const delta = e.deltaY > 0 ? 1 : -1   // 向下滚 = 下一张，向上滚 = 上一张
    utilities.scroll(viewport, { delta })
  })

  // 监听切片切换事件，更新 UI 上的切片编号
  viewport.element!.addEventListener(Enums.Events.STACK_SCROLL, () => {
    currentSlice.value = viewport.getCurrentImageIdIndex()
  })
}

onMounted(async () => {
  await initViewport()
  // loadImages() 会在用户选择文件夹后调用
})

onBeforeUnmount(() => {
  // 销毁工具组（释放全局注册，否则下次进入页面会冲突）
  if (toolGroup) {
    ToolGroupManager.destroyToolGroup("folderToolGroup")
    toolGroup = null
  }
  // 销毁渲染引擎，释放 WebGL 资源
  renderingEngine?.destroy()
  // 清理 Blob URL，释放内存
  for (const id of imageIds.value) {
    const url = id.replace("wadouri:", "")
    URL.revokeObjectURL(url)
  }
})
</script>
