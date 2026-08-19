<script lang="ts" setup>
import type { TableData, TableResponseData } from "@@/apis/tables/type"
import type { VxeFormInstance, VxeFormProps, VxeModalInstance, VxeModalListeners, VxeModalProps } from "vxe-pc-ui"
import type { VxeGridInstance, VxeGridListeners, VxeGridProps } from "vxe-table"
import { createTableDataApi, deleteTableDataApi, getTableDataApi, updateTableDataApi } from "@@/apis/tables"
import { VxeUI } from "vxe-pc-ui"

defineOptions({
  // 命名当前组件
  name: "VxeTable"
})

// #region vxe-grid
interface RowMeta extends TableData {
  /** vxe-table 自动添加上去的属性 */
  _VXE_ID?: string
  /** 用于标记背景色 */
  bg?: string
}

const xGridDom = useTemplateRef<VxeGridInstance<RowMeta>>("xGridDom")
const xGridOpt = reactive<VxeGridProps<RowMeta>>({
  // 唯一标识（被某些特定的功能所依赖 比如storage）
  id: "user",
  loading: true,
  // 保持原始值的状态，被某些功能所依赖，比如编辑状态、还原数据等（开启后影响性能，具体取决于数据量）
  keepSource: true,
  // 自动监听父元素的变化去重新计算表格
  autoResize: true,
  // NOTE: 分页配置项（含 pager-config 才会启用分页）
  pagerConfig: {
    // 对齐方式
    align: "right",
    // 每页大小
    pageSize: 10
  },
  // NOTE: 列表数据 (不能和代理同时存在)
  // data: [],
  /** 表单配置项 */
  formConfig: {
    // 所有项的标题宽度
    titleWidth: 80,
    // 所有项的标题对齐方式
    titleAlign: "right",
    // NOTE: 表单数据 (不能和代理同时存在)
    // data: {},
    // 项配置
    items: [
      {
        field: "username",
        title: "用户名",
        // 前缀配置项
        titlePrefix: {
          useHTML: true,
          content:
            "点击链接：<a class=\"link\" href=\"https://vxetable.cn\" target=\"_blank\">vxe-table官网</a>",
          icon: "vxe-icon-question-circle-fill"
        },
        // 项渲染器配置项
        itemRender: {
          // 渲染器名称
          name: "VxeInput",
          // 渲染的参数
          props: {
            type: "text",
            clearable: true,
            placeholder: "请输入用户名"
          },
          // 仅在启用代理时有效
          defaultValue: ""
        },
        resetValue: ""
      },
      {
        field: "phone",
        title: "手机号",
        itemRender: {
          name: "VxeInput",
          props: {
            type: "text",
            clearable: true,
            placeholder: "请输入手机号"
          },
          defaultValue: ""
        },
        resetValue: ""
      },
      {
        field: "roles",
        title: "角色",
        folding: true,
        itemRender: {
          name: "VxeSelect",
          props: {
            multiple: true,
            // 设置多选中每个选项显示值的最大字符数，如果超出显示省略号
            multiCharOverflow: -1,
            filterable: true,
            // 自定义过滤方法，只对 filterable 有效
            filterMethod: ({ searchValue, option }: { searchValue: string, option: any }) => {
              if (!searchValue) return true
              if (option.label.includes(searchValue)) return true
              return /\s/.test(searchValue) && searchValue.split(" ").some(keyword => option.label.includes(keyword))
            },
            clearable: true,
            options: [
              { label: "admin", value: "admin" },
              { label: "user", value: "user" },
              { label: "guest", value: "guest" }
            ],
            placeholder: "请选择角色"
          },
          defaultValue: null
        },
        resetValue: null
      },
      {
        field: "createTime",
        title: "创建时间",
        // 默认收起
        folding: true,
        itemRender: {
          defaultValue: []
        },
        resetValue: [],
        // 插槽
        slots: {
          // 自定义表单项
          default: "item-createTime"
        }
      },
      {
        // 所有项的内容对齐方式
        align: "right",
        // 折叠节点
        collapseNode: true,
        itemRender: {
          name: "VxeButtonGroup",
          // 渲染的参数
          props: {
            options: [
              { type: "submit", status: "primary", icon: "vxe-icon-search", content: "查询" },
              // NOTE: type="reset"重置功能只对配置 item-render 的项有效
              { type: "reset", icon: "vxe-icon-refresh", content: "重置" }
              // { type: "button", name: "reset", icon: "vxe-icon-refresh", content: "重置" }
            ]
          },
          // 渲染组件的事件
          events: {
            // click: ({ data, field }, { option, name, $event }) => {
            //   console.log({ data, field, option, name, $event })
            //   if (name === "reset") {
            //     xGridDom.value?.getFormItems().forEach((item) => {
            //       if (item.field) {
            //         // 重置表单项
            //         data[item.field] = item.resetValue
            //       }
            //     })
            //     xGridDom.value?.commitProxy("query")
            //   }
            // }
          }
        }
      }
    ]
  },
  /** 工具栏配置 */
  toolbarConfig: {
    // 导入按钮配置（需要设置 "import-config"）
    import: true,
    // 导出按钮配置（需要设置 "export-config"）
    export: true,
    // 打印按钮配置（需要设置 "print-config"）
    print: true,
    // 刷新按钮配置
    refresh: true,
    // 是否允许最大化显示
    zoom: true,
    // 自定义列配置
    custom: true,
    // 插槽
    slots: {
      // 左侧按钮列表
      buttons: "toolbar-btns"
    }
  },
  // 导入配置项
  importConfig: {},
  // 导出配置项
  exportConfig: {
    // 默认选中文件类型
    type: "csv",
    // 可选文件类型列表
    types: ["csv", "html", "xml", "txt"],
    // 输出数据的方式
    mode: "current",
    // 输出数据的方式列表，如果为 all，则会通过 proxy-config.ajax.queryAll 获取数据之后进行导出
    modes: ["current", "selected"],
    // 指定列(列必须在表中显示，否则被忽略)
    columns: [
      { field: "phone" },
      { field: "email" },
      { field: "status" },
      { field: "createTime" }
    ],
    // 列过滤方法，该函数的返回值用来决定是否过滤掉列
    columnFilterMethod({ column }) {
      return column.field !== undefined
    },
    // 在导出之前触发
    beforeExportMethod({ options }) {
      if (options.filename) {
        return
      }
      const proxyInfo = xGridDom.value?.getProxyInfo()
      // SMID
      if (proxyInfo && proxyInfo.form.querystring) {
        // 文件名
        options.filename = proxyInfo.form.querystring
      }
    }
  },
  // 打印配置项
  printConfig: {
    // 指定列
    columns: [
      { field: "phone" },
      { field: "email" },
      { field: "status" },
      { field: "createTime" }
    ],
    // 自定义文档的 css 样式信息
    style: `
    .my-title {
      text-align: center;
    }`,
    // 在打印之前触发，可以通过返回自定义打印的内容
    beforePrintMethod: ({ content, options }) => {
      console.log({ options })
      return `<h1 class="my-title">用户列表</h1>${content}`
    }
  },
  // 缩放配置项
  zoomConfig: {
    // 是否允许通过按下 ESC 键还原
    escRestore: true
  },
  /** 自定义列配置项 */
  customConfig: {
    // NOTE: 是否启用 localStorage 本地保存，会将列操作状态保留在本地（需要有 id）
    storage: {
      // 启用显示/隐藏列状态缓存
      visible: true,
      // 启用冻结列状态缓存
      fixed: true,
      // 启用列宽状态缓存
      resizable: true,
      // 启用列顺序缓存（popup操作模式允许列排序）
      sort: false
    },
    // 操作模式
    mode: "simple",
    // 列勾选之后是否实时同步
    immediate: false,
    // 是否允许自定义冻结列
    allowFixed: true,
    // 是否显示底部操作按钮
    showFooter: true,
    // NOTE: 计算公式绑定的单元格的插槽列不允许隐藏，否则公式会不生效
    // 是否允许列选中 返回值用来决定这一列的 checkbox 是否可以选中
    checkMethod: ({ column }) => !["username"].includes(column.field),
    // 是否显示列 返回值用来决定这一列的 checkbox 是否显示
    visibleMethod: ({ column }) => column.type === undefined
  },
  /** 列配置 */
  columns: [
    { type: "checkbox", width: 60 },
    {
      type: "expand",
      width: 60,
      slots: {
        // 只对 type=expand 有效，自定义展开后的内容模板
        content: "column-expand"
      }
    },
    { type: "seq", width: 60 },
    { field: "id", title: "ID", visible: false },
    { field: "username", title: "用户名" },
    { field: "roles", title: "角色", slots: { default: "column-roles" } },
    { field: "phone", title: "手机号", cellType: "string" },
    {
      field: "email",
      title: "邮箱",
      // 可编辑渲染器配置项
      editRender: {
        // 是否启用（优先级比edit-config高）
        enabled: true,
        name: "VxeInput",
        props: {
          placeholder: "请输入邮箱"
        },
        // 渲染组件的事件
        events: {
          change: ({ row, column }, { value }) => {
            crudStore.onModify(row.id, column.field, value)
          }
        }
      }
    },
    {
      field: "status",
      title: "状态",
      sortable: true,
      // 配置筛选条件
      filters: [
        { label: "启用", value: true },
        { label: "禁用", value: false }
      ],
      // 筛选是否允许多选，只对 filters 有效
      filterMultiple: false,
      // 默认的渲染器配置项
      cellRender: {
        name: "VxeSwitch",
        props: {
          size: "small",
          openLabel: "启用",
          closeLabel: "禁用",
          openValue: true,
          closeValue: false
        },
        events: {
          change: ({ row, column }, { value }) => {
            crudStore.onModify(row.id, column.field, value)
            xGridDom.value?.reloadRow(row)
          }
        }
      }
    },
    // showOverflow为false时，字符串自动折行且\n会被解析 (添加了css样式 white-space: pre-line;word-break: break-all;)
    // { field: "remark", title: "备注", showOverflow: false },
    {
      field: "createTime",
      title: "创建时间",
      sortable: true
    },
    {
      field: "operate",
      title: "操作",
      width: "150px",
      fixed: "right",
      showOverflow: false,
      slots: {
        default: "column-operate"
      }
    }
  ],
  // 校验规则配置项
  editRules: {
    email: [
      { required: true, message: "请输入邮箱" },
      { pattern: /^[a-z0-9]([\w.-])*[a-z0-9]@[a-z0-9]([a-z0-9-])*[a-z0-9]\.[a-z]{2,}$/i, message: "请输入正确的邮箱格式" }
    ]
  },
  // 可编辑配置项
  editConfig: {
    // 是否启用
    enabled: true,
    // 触发方式（不配置不生效）
    trigger: "click",
    // 编辑模式
    mode: "cell",
    // 是否显示单元格新增与修改状态（只对 keep-source 开启有效）
    showStatus: true
  },
  // 校验配置项
  validConfig: {
    // 当点击表格之外或者其他列之后，是否自动清除单元格的校验消息
    autoClear: true,
    // 校验消息提示方式
    msgMode: "full"
  },
  // 行配置信息
  rowConfig: {
    // 自定义行数据唯一主键的字段名（默认自动生成 _X_ROW_KEY，刷新后值会变）
    keyField: "id",
    // 当鼠标点击行时，是否要高亮当前行
    isCurrent: true,
    // 当鼠标移到行时，是否要高亮当前行
    isHover: false
  },
  // 列配置信息
  columnConfig: {
    // 每一列是否启用列宽调整
    resizable: true,
    // 每一列的最小宽度
    minWidth: 100,
    // 冻结列允许设置的最大数量（如果是分组，则一个分组算一个）
    maxFixedSize: 4
  },
  // 复选框配置项
  checkboxConfig: {
    // 是否保留勾选状态（需要有 row-config.keyField）仅对分页切换时有效
    // reserve: true,
    // 高亮勾选行
    highlight: true,
    // 是否允许勾选 返回值用来决定这一行 checkbox 是否可以勾选
    checkMethod: ({ row }) => row.status === false,
    // 是否显示勾选 返回值用来决定这一行的 checkbox 是否显示
    visibleMethod: ({ row }) => row.status === false
  },
  // 展开行配置项（不支持虚拟滚动）
  expandConfig: {
    // 展开列显示的字段名，可以直接显示在单元格中
    // labelField: "username",
    // 每次只能展开一行
    accordion: true
  },
  // 设置所有内容过长时显示为省略号（如果是固定列建议设置该值，提升渲染速度）
  showOverflow: "tooltip",
  // 鼠标配置项
  mouseConfig: {
    // 开启单元格选中功能（只对 edit-config.mode=cell 有效）
    selected: false
  },
  // 按键配置项
  keyboardConfig: {
    // 开启方向键功能（对 mouse-config.selected=true 有效）
    isArrow: true
  },
  // 右键菜单配置项
  menuConfig: {
    // 触发方式
    trigger: "default",
    // 内容的右键菜单
    body: {
      // 菜单配置
      options: [
        [
          {
            // 菜单键值
            code: "bg",
            // 菜单名称
            name: "标记",
            // 前缀图标
            prefixIcon: "vxe-icon-flag",
            // 是否可视
            visible: true,
            // 是否禁用
            disabled: false,
            // 二级菜单（最多只允许有二级）
            children: [
              { code: "bg-green", name: "绿色" },
              { code: "bg-yellow", name: "黄色" },
              { code: "bg-default", name: "默认" }
            ]
          }
        ]
      ]
    }
  },
  // 给行附加 className
  rowClassName: ({ row }) => {
    if (row.bg) {
      return row.bg
    }
    return null
  },
  // 是否显示表尾
  showFooter: true,
  // 表尾数据（优先级比 footerMethod 高）
  // footerData: [
  //   {
  //     username: "-",
  //     roles: "-",
  //     phone: "-",
  //     email: "-",
  //     status: "启用：7条",
  //     createTime: "-",
  //   },
  // ],
  // 表尾的数据获取方法，返回一个二维数组
  footerMethod({ columns, data }) {
    return [
      columns.map((column, columnIndex) => {
        if (columnIndex === 0 || column.field === undefined) {
          return ""
        } else if (column.field === "status") {
          return `启用：${data.reduce((sum, row) => sum + (row.status ? 1 : 0), 0)}条`
        }
        return "-"
      })
    ]
  },
  // 筛选配置项
  filterConfig: {
    // 所有列是否使用服务端筛选
    remote: true
  },
  // 排序配置项
  sortConfig: {
    // 默认排序（只会在初始化时被触发一次）
    defaultSort: {
      // 列字段名
      field: "id",
      // 排序方式（asc升序 desc降序）
      order: "desc"
    },
    // 所有列是否使用服务端排序
    remote: true,
    // 是否启用多列组合筛选
    multiple: false,
    // 只对 multiple 有效，是否按照先后触发顺序进行排序
    chronological: true
  },
  /** 数据代理配置项（基于 Promise API） */
  proxyConfig: {
    // 是否自动加载查询数据，默认为 true
    autoLoad: true,
    // 启用动态序号代理（分页之后索引自动计算为当前页的起始序号）
    seq: true,
    // 表单代理
    form: true,
    // 是否代理筛选（只对 filter-config.remote=true 时有效）
    filter: true,
    // 是否代理排序（只对 sort-config.remote=true 时有效）
    sort: true,
    // 获取响应的值配置（针对分页）
    response: {
      // 只对 pager-config 配置了有效，响应结果中获取数据列表的属性（分页场景）
      result: "result",
      // 只对 pager-config 配置了有效，响应结果中获取分页的属性（分页场景）
      total: "total"
    },
    // 代理配置
    ajax: {
      // 接收 Promise
      query: ({ page: { currentPage, pageSize }, form, filters, sort, sorts }) => {
        console.log({ currentPage, pageSize, form, filters, sort, sorts })
        xGridOpt.loading = true
        crudStore.clearTable()
        return new Promise((resolve) => {
          let total = 0
          let result: RowMeta[] = []
          // 加载数据
          const callback = (res: TableResponseData) => {
            if (res?.data) {
              // 总数
              total = res.data.total
              // 列表数据
              result = res.data.list
            }
            xGridOpt.loading = false
            // 返回值有格式要求，详情见 vxe-table 官方文档
            resolve({ total, result })
          }
          // 接口需要的参数
          const params = {
            currentPage,
            size: pageSize,
            username: form.username,
            phone: form.phone,
            roles: form.roles === null ? undefined : form.roles.join(","),
            createTime: form.createTime.length > 0 ? form.createTime.join(",") : undefined
          }
          // 调用接口
          getTableDataApi(params).then(callback).catch(callback)
        })
      }
    }
  }
})
const xGridEvent: VxeGridListeners<RowMeta> = {
  // 只对 form-config 配置时有效，表单提交时会触发该事件
  formSubmit() {
    console.log("Form Submit")
  },
  // 只对 form-config 配置时有效，表单重置时会触发该事件
  formReset() {
    console.log("Form Reset")
  },
  // 只对 menu-config 配置时有效，当点击右键菜单时会触发该事件
  menuClick: ({ menu, type, row, rowIndex, column, columnIndex, $event }) => {
    console.log({ menu, type, row, rowIndex, column, columnIndex, $event })
    if (row === undefined) {
      return
    }
    switch (menu.code) {
      case "bg-green":
        row.bg = "bg-green"
        break
      case "bg-yellow":
        row.bg = "bg-yellow"
        break
      case "bg-default":
        row.bg = ""
        break
    }
  }
}
// #endregion

// #region vxe-modal
const xModalDom = useTemplateRef<VxeModalInstance>("xModalDom")
const xModalOpt = reactive<VxeModalProps>({
  className: "vxe-modal--v46",
  // 窗口的标题
  title: "",
  // 窗口的高度
  // height: 500,
  // 窗口宽度
  // width: "60%",
  // 窗口打开时自动最大化显示
  fullscreen: false,
  // 标题是否标显示最大化与还原按钮
  showZoom: true,
  // 是否显示关闭按钮
  showClose: true,
  // 是否允许点击遮罩层关闭窗口
  maskClosable: true,
  // 是否允许按 Esc 键关闭窗口
  escClosable: true,
  // // 是否显示底部栏
  showFooter: true,
  // 在窗口关闭时销毁内容
  destroyOnClose: false,
  // 在窗口隐藏之前执行，可以返回 Error 阻止关闭，支持异步
  beforeHideMethod: ({ type }) => {
    console.log("beforeHideMethod", type)
    xFormDom.value?.clearValidate()
    return Promise.resolve()
  }
})
const xModalEvent: VxeModalListeners = {
  // 显示时触发
  show: () => {
    console.log("🚀 ~ show")
  },
  // 隐藏时触发
  hide: ({ type }) => {
    console.log("🚀 ~ hide", type)
    const $form = xFormDom.value
    if ($form) {
      $form.reset()
      $form.clearValidate()
      // 重置自定义表单项
      $form.getItems().forEach((item) => {
        if (item.slots?.default) {
          xFormOpt.data[item.field] = item.resetValue
        }
      })
      // 重置表单数据(解决reset后数据不清空的问题)
      delete xFormOpt.data.id
      // xFormOpt.data.id = 0
    }
  }
}
// #endregion

// #region vxe-form
const xFormDom = useTemplateRef<VxeFormInstance>("xFormDom")
const xFormOpt = reactive<VxeFormProps>({
  // 所有项的栅格占据的列数
  span: 24,
  // 所有项的标题宽度
  titleWidth: 80,
  // 是否显示标题冒号
  titleColon: false,
  // 所有项的标题对齐方式
  titleAlign: "right",
  /** 表单数据 (组件中使用字段或有校验规则时，data参数必须存在) */
  data: {
    username: "",
    password: "",
    status: true,
    reason: ""
  },
  /** 项列表 */
  items: [
    // NOTE: 隐藏字段来解决reset无效
    // {
    //   field: "id",
    //   title: "ID",
    //   visible: true,
    //   showTitle: true,
    //   vertical: false,
    //   itemRender: {
    //     name: "VxeInput",
    //     props: {
    //       disabled: true
    //     },
    //   },
    //   resetValue: 0
    // },
    {
      field: "username",
      title: "用户名",
      itemRender: {
        name: "VxeInput",
        props: {
          placeholder: "请输入"
        }
      },
      resetValue: ""
    },
    {
      field: "password",
      title: "密码",
      itemRender: {
        name: "VxeInput",
        props: {
          placeholder: "请输入"
        }
      },
      resetValue: ""
    },
    {
      field: "status",
      title: "状态",
      itemRender: {
        name: "VxeRadioGroup",
        props: {
          options: [
            { label: "启用", value: true },
            { label: "禁用", value: false }
          ],
          placeholder: "请选择"
        },
        events: {
          change: ({ data, field }, { label }) => {
            console.log({ data, field, label })
            xFormDom.value?.clearValidate("reason")
          }
        }
      },
      resetValue: true as any
    },
    {
      // 返回值用来决定该项是否显示，相比visible(默认是否显示)是动态的
      visibleMethod: ({ data }) => {
        return data.status === false
      },
      field: "reason",
      title: "理由",
      itemRender: {
        name: "VxeTextarea",
        props: {
          rows: 3,
          placeholder: "请输入理由"
        }
      },
      resetValue: ""
    }
    // {
    //   align: "right",
    //   itemRender: {
    //     // NOTE: $buttons 旧版本用法,好处是按钮可以独立监听事件
    //     name: "$buttons",
    //     children: [
    //       {
    //         props: {
    //           content: "取消"
    //         },
    //         events: {
    //           click: () => xModalDom.value?.close()
    //         }
    //       },
    //       {
    //         props: {
    //           type: "submit",
    //           content: "确定",
    //           status: "primary"
    //         },
    //         events: {
    //           click: () => crudStore.onSubmitForm()
    //         }
    //       }
    //     ]
    //   }
    // }
  ],
  /** 校验规则 */
  rules: {
    username: [
      { required: true, message: "请输入用户名" }
    ],
    password: [
      {
        required: true,
        validator: ({ itemValue }) => {
          switch (true) {
            case !itemValue:
              return new Error("请输入密码")
            case !itemValue.trim():
              return new Error("空格无效")
          }
        }
      }
    ],
    status: [
      { required: true, message: "请选择状态" }
    ],
    reason: [
      { required: true, message: "请输入理由" }
    ]
  }
})
// #endregion

// #region 增删改查
const crudStore = reactive({
  /** 表单类型，true 表示修改，false 表示新增 */
  isUpdate: true,
  /** 加载表格数据 */
  commitQuery: () => xGridDom.value?.commitProxy("query"),
  /** 清空表格数据 */
  clearTable: () => xGridDom.value?.reloadData([]),
  /** 新增后是否跳入最后一页 */
  afterInsert: () => {
    const pager = xGridDom.value?.getProxyInfo()?.pager
    if (pager) {
      const currentTotal = pager.currentPage * pager.pageSize
      if (currentTotal === pager.total) {
        ++pager.currentPage
      }
    }
  },
  /** 删除后是否返回上一页 */
  afterDelete: () => {
    const tableData: RowMeta[] = xGridDom.value!.getData()
    const pager = xGridDom.value?.getProxyInfo()?.pager
    if (pager && pager.currentPage > 1 && tableData.length === 1) {
      --pager.currentPage
    }
  },
  /** 点击显示弹窗 */
  onShowModal: (row?: RowMeta) => {
    if (row) {
      crudStore.isUpdate = true
      xModalOpt.title = "修改用户"
      // 赋值
      xFormOpt.data = { ...row }
    } else {
      crudStore.isUpdate = false
      xModalOpt.title = "新增用户"
    }
    // 禁用表单项
    const props = xFormOpt.items?.[0]?.itemRender?.props
    props && (props.disabled = crudStore.isUpdate)
    xModalDom.value?.open()
  },
  /** 确定并保存 */
  onSubmitForm: () => {
    if (xFormOpt.loading) return
    // 表单校验
    xFormDom.value?.validate((errMap) => {
      if (errMap) return
      xModalOpt.loading = true
      const callback = () => {
        xModalOpt.loading = false
        xModalDom.value?.close()
        VxeUI.modal.message({ status: "success", content: "操作成功" })
        !crudStore.isUpdate && crudStore.afterInsert()
        crudStore.commitQuery()
      }
      const http = crudStore.isUpdate ? updateTableDataApi(xFormOpt.data) : createTableDataApi(xFormOpt.data)
      http.then(callback).catch(() => {
        VxeUI.modal.message({ status: "error", content: "操作失败" })
        xModalOpt.loading = false
      })
    })
  },
  /** 删除 */
  onDelete: (row?: RowMeta) => {
    let ids = []
    if (row === undefined) {
      // 获取当前已选中的行数据
      const selected = xGridDom.value?.getCheckboxRecords()
      if (!selected || selected.length === 0) {
        VxeUI.modal.message({
          content: "请至少选择一条数据",
          status: "warning"
        })
        return
      }
      ids = selected.map(item => item.id)
    } else {
      ids = [row.id]
    }
    VxeUI.modal.confirm("确定要删除吗？").then((type) => {
      if (type === "confirm") {
        // 执行删除操作
        console.log("删除的ID：", ids)
        ids.forEach((id) => {
          deleteTableDataApi(id).then(() => {
            VxeUI.modal.message({ status: "success", content: "删除成功！" })
            crudStore.afterDelete()
            crudStore.commitQuery()
          })
        })
      }
    })
  },
  onModify: (id: number, field: string, value: any) => {
    console.log("🚀 ~ onModify", { id, field, value })
  },
  onRevertRow: async (row: RowMeta) => {
    const $grid = xGridDom.value
    if ($grid) {
      const type = await VxeUI.modal.confirm("您确定要还原数据吗?")
      if (type === "confirm") {
        // 只对 keep-source 开启有效，还原指定行 row 或者整个表格的数据
        await $grid.revertData(row)
      }
    }
  },
  /** 更多自定义方法 */
  moreFn: () => { }
})
// #endregion
</script>

<template>
  <div class="app-container">
    <el-alert
      title="数据来源"
      type="success"
      description="由 Apifox 提供在线 Mock，数据不具备真实性，仅供简单的 CRUD 操作演示"
      show-icon
    />
    <el-alert
      title="注意"
      type="warning"
      description="当前示例对应的 Vxe Table 版本适配 4.7+"
      show-icon
    />
    <!-- 表格 -->
    <vxe-grid class="bgtable-style" ref="xGridDom" v-bind="xGridOpt" v-on="xGridEvent">
      <!-- 搜索 -->
      <template #item-createTime="{ data, field }">
        <el-date-picker
          class="w-full"
          v-model="data[field]"
          type="daterange"
          start-placeholder="开始日期"
          end-placeholder="截止日期"
          value-format="YYYY-MM-DD"
          :editable="false"
          clearable
        />
      </template>
      <!-- 左侧按钮列表 -->
      <template #toolbar-btns>
        <vxe-button status="primary" icon="vxe-icon-add" content="新增用户" @click="crudStore.onShowModal()" />
        <vxe-button status="danger" icon="vxe-icon-delete" content="批量删除" @click="crudStore.onDelete()" />
      </template>
      <!-- 展开列 -->
      <template #column-expand="{ row }">
        <div style="padding: 20px">
          <ul>
            <li>
              <span>ID：</span>
              <span>{{ row.id }}</span>
            </li>
            <li>
              <span>UserName：</span>
              <span>{{ row.username }}</span>
            </li>
            <li>
              <span>CreateTime：</span>
              <span>{{ row.createTime }}</span>
            </li>
          </ul>
        </div>
      </template>
      <!-- 角色列 -->
      <template #column-roles="{ row, column }">
        <el-tag
          v-for="(role, index) in row[column.field].split(',')"
          :key="index"
          :type="role === 'admin' ? 'primary' : 'warning'"
          effect="plain"
        >
          {{ role }}
        </el-tag>
      </template>
      <!-- 操作列 -->
      <template #column-operate="{ row }">
        <vxe-button mode="text" status="primary" content="修改" @click="crudStore.onShowModal(row)" />
        <vxe-button mode="text" status="danger" content="删除" @click="crudStore.onDelete(row)" />
        <el-button v-if="xGridDom?.isUpdateByRow(row)" link type="warning" @click="crudStore.onRevertRow(row)">
          重置
        </el-button>
      </template>
    </vxe-grid>

    <!-- 弹窗 -->
    <vxe-modal ref="xModalDom" v-bind="xModalOpt" v-on="xModalEvent">
      <!-- 表单 -->
      <vxe-form ref="xFormDom" v-bind="xFormOpt" />
      <!-- 底部按钮 -->
      <template #footer>
        <vxe-button content="取消" @click="xModalDom?.close()" />
        <vxe-button status="primary" content="确定" @click="crudStore.onSubmitForm()" />
      </template>
    </vxe-modal>
  </div>
</template>

<style lang="scss" scoped>
.el-alert {
  margin-bottom: 20px;
}

/* 自定义表格背景颜色 */
/* 深度选择器:样式规则应用到当前组件的所有子组件 */
:deep(.bgtable-style.vxe-grid .vxe-body--row.bg-green) {
  background-color: #b5e6a2;
}

:deep(.bgtable-style.vxe-grid .vxe-body--row.bg-yellow) {
  background-color: #ffff00;
}

/* 全局选择器:样式规则应用到全局 */
/* :global(.bgtable-style.vxe-grid .vxe-body--row.bg-green) {
  background-color: #b5e6a2;
}
:global(.bgtable-style.vxe-grid .vxe-body--row.bg-yellow) {
  background-color: #ffff00;
} */
</style>
