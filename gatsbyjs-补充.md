## 常见问题

1. 打包报错, 报window不识别的话，需要对window判断undefined, 例如
`const type = typeof window !== "undefined" ? window.location.hash.replace('#', '') : 'phone';`
[官方文档](https://www.gatsbyjs.org/docs/debugging-html-builds/)

2. 打包添加路径前缀[官方文档](https://www.gatsbyjs.org/docs/path-prefix/), 调整了gatsby-config.js中pathPrefix，保持跟部署目录一致, 同时注释掉assetPrefix(生产环境下使用cdn前缀),
构建指令用`gatsby build --prefix-paths`
服务器运行指令用`gatsby serve --prefix-paths`

## pngquant-bin 抓取失败解决方案

因为网络问题，可能导致 pngquant-bin 包下载失败, 这需要手动配置 yarn 的代理
`yarn config set proxy http://127.0.0.1:1080/`, 其中 1080 指的是本地 ssr 使用的端口号
可以在 ssr 的客户端设置等中查看

或者在 dns 里添加如下内容，防止 dns 污染

``` hosts
199.232.68.133 raw.githubusercontent.com
```
## swiper部分图模糊

``` js
useEffect(() => {
        if (swiper) {
            const slides = swiper.slides;

            Object.values(slides).forEach((elem) => {
                if (elem.querySelector && elem.classList.contains('swiper-slide-duplicate')) {
                    elem.querySelector('picture > img').style.opacity = 1;
                }
            });
        }
    }, [swiper]);
```