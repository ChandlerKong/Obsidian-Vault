# Java 后端借助poi-tl动态生成 Word 解决方案

## 1. 动态 Word 生成

### 1.1 方式选择

#### 选择 poi-tl
选择原因：
1. 支持 `.docx` 原生 Word 模板，所见即所得，可视化设计
2. 语法简洁，使用 `${name}`、`{{table}}` 直接填充（推荐直接使用新版语法 `{{}}`）
3. 支持列表循环、条件判断(后续补充)、图片、表格嵌套
4. 代码量低，易于集成使用

### 1.2 引入依赖

⚠️ **注意**：对于 JDK 不同版本需要更换依赖版本
- JDK 8 ~ 11：poi-tl 1.10.0
- JDK 17：poi-tl 1.12.0

```xml
<dependency>
    <groupId>com.deepoove</groupId>
    <artifactId>poi-tl</artifactId>
    <version>1.10.0</version>
</dependency>
```

### 1.3 Word 模板语法说明

#### 普通模板使用 `{{}}`
![Word模板语法示例](images/word-template-demo.png)

### 1.4 代码实现

#### 4.1 定义入参 class

```java
import lombok.Data;
import java.util.List;
import java.util.Map;

@Data
public class ParamTemplate {
    /**
     * 模板文件路径
     */
    private String templatePath;
    
    /**
     * 参数列表
     */
    private Map<String, String> params;
    
    /**
     * 列表参数合集
     */
    private Map<String, List<Object>> listParams;
    
    /**
     * 图片
     */
    private Map<String, ImageTemplate> imageTemplates;

    public ParamTemplate(String templatePath,
                         Map<String, String> params,
                         Map<String, List<Object>> listParams,
                         Map<String, ImageTemplate> imageTemplates) {
        this.templatePath = templatePath;
        this.params = params;
        this.listParams = listParams;
        this.imageTemplates = imageTemplates;
    }

    public ParamTemplate(String templatePath, Map<String, String> params) {
        this.templatePath = templatePath;
        this.params = params;
    }
}
```

```java
// 对应图片文件
import com.deepoove.poi.data.PictureType;
import lombok.Data;
import java.io.InputStream;

@Data
public class ImageTemplate {
    private int width;
    private int height;
    private InputStream input;
    private PictureType pictureType;

    public ImageTemplate(int width, int height, InputStream input) {
        this.width = width;
        this.height = height;
        this.input = input;
    }
}
```

#### 4.2 实现方法

```java
public static byte[] generateWordFromTemplate(ParamTemplate paramTemplate) {
    // 1. 构造渲染参数和渲染策略
    Map<String, Object> params = new HashMap<>();
    Configure config = buildRenderConfig(paramTemplate, params);

    // 2. 渲染模板 (需要先将模板拷贝 避免污染)
    String path = copyTempFile(paramTemplate.getTemplatePath());
    XWPFTemplate template = XWPFTemplate.compile(path, config).render(params);

    // 3. 写入文件 & 返回字节流
    try (FileOutputStream fos = new FileOutputStream(path)) {
        template.write(fos);
        fos.flush(); // 确保写入完毕
        return Files.readAllBytes(Paths.get(path));
    } catch (IOException e) {
        throw new RuntimeException("生成 Word 文件失败", e);
    } finally {
        // 清理资源
        if (template != null) {
            try {
                template.close();
            } catch (IOException ignored) {}
        }
        try {
            Files.deleteIfExists(Paths.get(path));
        } catch (IOException ignored) {}
    }
}

/**
 * 构建渲染配置和参数
 */
private static Configure buildRenderConfig(ParamTemplate paramTemplate, Map<String, Object> params) {
    LoopRowTableRenderPolicy tablePolicy = new LoopRowTableRenderPolicy();
    ConfigureBuilder configBuilder = Configure.builder();

    // 普通字段
    if (paramTemplate.getParams() != null) {
        params.putAll(paramTemplate.getParams());
    }

    // List 类型字段绑定策略
    if (paramTemplate.getListParams() != null && !paramTemplate.getListParams().isEmpty()) {
        paramTemplate.getListParams().forEach((key, value) -> {
            configBuilder.bind(key, tablePolicy);
            params.put(key, value);
        });
    }

    // 图片处理
    if (paramTemplate.getImageTemplates() != null) {
        paramTemplate.getImageTemplates().forEach((key, value) -> {
            PictureRenderData image = new PictureRenderData(
                    value.getWidth(), value.getHeight(), value.getPictureType(), value.getInput());
            params.put(key, image);
        });
    }

    return configBuilder.build();
}

/**
 * 将项目中的模板文件拷贝到根目录下
 * @return
 */
private static String copyTempFile(String templeFilePath) {
    try (InputStream inputStream = SetWordTemplate.class.getClassLoader().getResourceAsStream(templeFilePath)) {
        File tempFile = File.createTempFile(String.valueOf(System.currentTimeMillis()), ".docx");
        FileUtils.copyInputStreamToFile(inputStream, tempFile);
        return tempFile.getPath();
    } catch (IOException e) {
        log.error("模板转换失败:{}", e.getMessage());
        throw new RuntimeException("模板转换失败");
    }
}
```

### 1.5 特殊情况说明

#### 1. List 嵌套
param 传 key: `groupList`, key: `List<Map>`

```java
groupList = [
    {name: "分组0", children: [{item: "子项0"}, {item: "子项1"}]},
    {name: "分组1", children: [{item: "子项0"}, {item: "子项1"}]},
    {name: "分组2", children: [{item: "子项0"}, {item: "子项1"}]}
]
```

**错误写法（AI与文档推荐）：**
```
{{#groupList}}
    {{name}}
        {{#children}}
            {{item}}
        {{/children}}
{{/groupList}}
```

测试发现报错：`Mismatched start/end tags: No start mark found for end mark {{/children}}`

**正确写法：**
```
{{?groupList}}
    {{name}}
        {{?children}}
            {{item}}
        {{/children}}
{{/groupList}}
```

**为什么使用 `?` 而不是 `#`（AI回答如下）：**

1. **poi-tl 的 Mustache 兼容性**
   poi-tl 虽然兼容 Mustache 语法（`#`），但在 Word 的实际解析中，Word 的 XML 结构很复杂，有时段落、换行、空格等会被 Word 拆成多个节点，导致 Mustache 解析器找不到正确的标签配对，出现"标签不匹配"报错。

2. **`?` 语法的优势**
   poi-tl 的 `?` 语法是为了解决 Word 结构复杂导致的标签不匹配问题，无论是表格还是段落，只要是循环，`?` 都更健壮。即使是普通段落，只要用 `?`，就能避免标签不匹配的坑。

3. **官方建议**
   "推荐所有循环（无论表格还是段落）都用 `?` 语法，避免 Word 结构导致的标签不匹配。"

#### 2. 表格嵌套

| 分组名称 | 子项1 | 子项2 |
|---------|-------|-------|
| {{?groupList}} |       |       |
| {{name}} | {{?children}} |       |
|          | {{item}} |       |
|          | {{/children}} |       |
| {{/groupList}} |       |       |

会出现报错：`Mismatched start/end tags: No end iterable mark found for start mark {{?groupList}}null`

**解决方案：** 暂时没有找到解决方案，这种复杂嵌套推荐使用 Excel 组织数据结构手动填充数据，虽然代码量多，但是实现更灵活。

---

## 生成 Word 转 PDF

### 1. 转换方案选择

目前常用的方案有 **Aspose** 和 **LibreOffice**，两者代码实现都很简单，转换效果也不错。

- **Aspose**：商业收费软件，免费版有水印（可自行查找**版）。
- **LibreOffice**：开源免费, 需要部署环境安装LibreOffice，实际使用需要控制并发与文件大小，避免对服务器整体造成影响。

---

### 2. Aspose 实现方案

#### a. 依赖注入

可以直接下载 jar 包，注入 maven 依赖后直接使用：

```xml
<dependency>
  <groupId>com.aspose</groupId>
  <artifactId>aspose-words</artifactId>
  <version>15.8.0</version>
  <scope>system</scope>
  <systemPath>${project.basedir}/src/main/resources/lib/aspose-words-15.8.0-jdk16.jar</systemPath>
</dependency>
```

#### b. 实际使用

**基本用法：**

```java
// 先创建一个临时文件用来存储 PDF
String pdfPath = FileUtils.getTempDirectoryPath() + System.currentTimeMillis() + ".pdf";

/**
 * word转pdf
 *
 * @param wordPath word文件保存的路径
 * @param pdfPath  转换后pdf文件保存的路径
 */
public static void wordToPdf(String wordPath, String pdfPath) throws Exception {
    // 获取许可证
    getLicense();
    // 加载 Word 文档
    Document doc = new Document(wordPath);
    // 设置 PdfSaveOptions
    PdfSaveOptions options = new PdfSaveOptions();
    options.setSaveFormat(SaveFormat.PDF);
    // 保存为 PDF
    try (FileOutputStream os = new FileOutputStream(pdfPath)) {
        doc.save(os, options);
    }
}
```

---

#### c. 常见问题与解决思路

##### 1. 字体文件缺失导致转换乱码

- **场景**：在服务器或 Docker 环境下运行，可能会因缺少字体导致 PDF 乱码。
- **解决方案一**：将字体文件放在服务器的字体目录，Docker 可在启动时拷贝字体。

  ```dockerfile
  # 使用带完整字体库的基础镜像
  FROM openjdk:17-jdk-slim
  # 拷贝字体
  COPY fonts/ /usr/share/fonts/truetype/custom/
  # 刷新字体缓存
  RUN fc-cache -fv
  ```

- **解决方案二**：将字体文件放在项目的 `resources/fonts` 目录下，导出时拷贝到临时目录后再进行转换（只需转换一次）。

  ```java
  private final static String[] FONT_PATHS = {"fonts/Songti.ttc"};
  fontPath = copyTempFileFont(FONT_PATHS);

  /**
   * 将项目中的字体文件拷贝到临时目录
   * @return 字体目录路径
   */
  private static String copyTempFileFont(String... fontPath) {
      String tempDir = System.getProperty("java.io.tmpdir");
      File fontDir = new File(tempDir, "fonts");
      if (!fontDir.exists()) {
          fontDir.mkdirs(); // 创建目录
      }
      for (String path : fontPath) {
          File tempFile = new File(fontDir, new File(path).getName());
          if (!tempFile.exists()) {
              try (InputStream inputStream = Object.class.getClassLoader().getResourceAsStream(path)) {
                  FileUtils.copyInputStreamToFile(inputStream, tempFile);
              } catch (IOException e) {
                  throw new RuntimeException("字体文件转换失败，请稍候重试");
              }
          }
      }
      return fontDir.getPath() + "/";
  }
  ```

  **带字体目录的转换方法：**

  ```java
  /**
   * word转pdf（指定字体目录）
   *
   * @param wordPath word文件保存的路径
   * @param pdfPath  转换后pdf文件保存的路径
   * @param fontPath 字体目录
   */
  public static void wordToPdf(String wordPath, String pdfPath, String fontPath) throws Exception {
      // 获取许可证
      getLicense();
      // 设置字体文件夹
      FontSettings.setFontsFolder(fontPath, false);
      // 加载 Word 文档
      Document doc = new Document(wordPath);
      // 设置 PdfSaveOptions
      PdfSaveOptions options = new PdfSaveOptions();
      options.setSaveFormat(SaveFormat.PDF);
      // 保存为 PDF
      try (FileOutputStream os = new FileOutputStream(new File(pdfPath))) {
          doc.save(os, options);
      }
  }
  ```

3. LibreOffice 实现方案
    1. 官网下载安装： https://zh-cn.libreoffice.org/
    2. 实现
    a. 直接使用命令行执行
            public static void wordToPdfByLibreOffice(String inputPath, String outputDir) throws Exception {
    String command = String.format(
        "libreoffice --headless --convert-to pdf \"%s\" --outdir \"%s\"",
        inputPath, outputDir
    );
    Process process = Runtime.getRuntime().exec(command);
    int exitCode = process.waitFor();
    if (exitCode == 0) {
        System.out.println("转换成功！");
    } else {
        System.out.println("转换失败，exitCode=" + exitCode);
    }
} 
  b. 
   1. 引入依赖
     <!-- JODConverter（调用 LibreOffice 转换） -->
        <dependency>
            <groupId>org.jodconverter</groupId>
            <artifactId>jodconverter-local</artifactId>
        </dependency>
    2. 代码实现
    /**
     * 转换为PDF(同时适用于 word excel)
     * @param file
     * @return
     * @throws OfficeException
     * @throws IOException
     */
    public File convertToPdf(File file) throws OfficeException, IOException {
        File tempPdfFile = File.createTempFile(String.valueOf(System.currentTimeMillis()), ".pdf");
        LocalOfficeManager officeManager = null;
        try {
            officeManager = (LocalOfficeManager.builder().install()).build();
            officeManager.start();
            (LocalConverter.builder().officeManager(officeManager)).build().convert(file).to(tempPdfFile).execute();
        } finally {
            if (officeManager != null) {
                officeManager.stop();
            }
        }
        return tempPdfFile;
    }

    3. 部署服务器、docker需要安装LibreOffice, 需要安装字体文件
    DOckerFile 参考示例
    # 使用带完整字体库的基础镜像
FROM openjdk:17-jdk-slim

# 1. 设置阿里云源并安装依赖（含中文字体支持）
RUN sed -i 's/deb.debian.org/mirrors.aliyun.com/g' /etc/apt/sources.list && \
    echo "deb http://mirrors.aliyun.com/debian bookworm main contrib non-free" > /etc/apt/sources.list && \
    apt-get update && \
    apt-get install -y --no-install-recommends \
        dpkg \
        libssl3 \
        libnss3 \
        libxslt1.1 \
        libdbus-1-3 \
        libnspr4 \
        libcurl4 \
        libgtk-3-0 \
        libglib2.0-0 \
        libxinerama1 \
        libcairo2 \
        libfreetype6 \
        libxcb-shm0 \
        libx11-xcb1 \
        libxrender1 \
        libxtst6 \
        libxml2 \
        openssl \
        fontconfig \
        fonts-dejavu \
        fonts-wqy-microhei && \
    ln -sf /usr/lib/x86_64-linux-gnu/libssl.so.3 /usr/lib/x86_64-linux-gnu/libssl3.so && \
    ldconfig && \
    rm -rf /var/lib/apt/lists/*

# 2. 拷贝中文字体（如 SimSun.ttc）并注册
COPY fonts/ /usr/share/fonts/truetype/custom/
RUN fc-cache -fv

# 3. 安装 LibreOffice
WORKDIR /tmp
COPY LibreOffice_25.2.3_Linux_x86-64_deb.tar.gz .
RUN tar -xzf LibreOffice_25.2.3_Linux_x86-64_deb.tar.gz && \
    DEB_DIR=$(find . -type d -name "LibreOffice*") && \
    dpkg -i $DEB_DIR/DEBS/*.deb && \
    rm -rf /tmp/LibreOffice*

# 4. 验证 LibreOffice 所有依赖
RUN ldd /opt/libreoffice25.2/program/soffice.bin | grep -v "not found"

# 5. 设置环境变量
ENV LIBREOFFICE_HOME=/opt/libreoffice25.2/program \
    PATH="${PATH}:/opt/libreoffice25.2/program" \
    LANG=C.UTF-8 \
    TZ=Asia/Shanghai