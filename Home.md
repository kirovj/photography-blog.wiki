# 摄影类博客生成器

> 原主题 - HTML5 UP [Multiverse | HTML5 UP](https://html5up.net/multiverse)



DEMO: [https://photograph.wuyiting.cn/](https://photograph.wuyiting.cn/)

## 特点

- Fully Responsive
- HTML5 + CSS3
- FontAwesome Icons
- Multi-level Albums Support
- Basic Breadcrumbs
- Automated Image Fit
- Easy Config With JSON
- Faster



## 使用说明

1. 克隆此仓库

2. 在根目录下建一个 `config.json` 文件作为配置文件

   config example:

   ```json
   {
     "title": "My Blog",
     "description": "My Blog description",
     "author": "author name",
     "children": [
       {
         "title": "a dog image",
         "description": "description of this image",
         "url": "a image url"
       },
       {
         "title": "a image collection,",
         "description": "description of this collection",
         "url": "a thumbnail of this collection",
         "children": [ // a collection must have children field
           {
             "url": "a image url"
           }
         ]
       }
     ]
   }
   ```

   **说明:**

   - json的根结点将生成网站的首页
   - json节点有两类：相册类和图片类
   - 相册类的节点会单独生成一个页面
   - 如果节点是一个相册类的节点，则必须包含 **children** 和 **title** 字段，title字段会用于生成url
   - 图片节点必须有url字段

3. 执行

   ```bash
   cd project_dir
   ./blog-cli
   
   ```

4. 根目录下会生成一个 `public` 文件夹，将此文件夹作为网站根目录即可


## 开发

使用rust

### 依赖项

- Rust Environment
- Tera
- Serde
- Serde_json
- Urlencoding

### 默认配置

在根目录下的 ` src/config.rs`文件中

### 模板
目前仅支持单模板，默认模板位于 `template/index.html`   
所有的页面都会使用此主题
模板引擎使用 Tera https://tera.netlify.app/docs/


