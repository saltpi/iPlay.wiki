程序界面的第7个图标点开会显示web页面，web主页可以在设置中配置

在窗口顶部的第3个小图标提供了脚本注入的功能，页面加载后执行自定义js代码

![image](https://github.com/user-attachments/assets/6ec785d7-2b3f-4263-be50-51fe6d60136b)

比如希望网页调用原生播放器播放视频，这里使用了网上提供的脚本，这个脚本只在某个网站有效

```js
const rewrites = [
    {
        pattern: /x\/player\/wbi\/playurl/,
        handle: (text) => {
            const data = JSON.parse(text);
            console.log(data)
            if (data) {
                localStorage.setItem("@source", JSON.stringify(data));
            }
        }
    },
];
const originalOpen = XMLHttpRequest.prototype.open;
XMLHttpRequest.prototype.open = function (method, url) {
    const target = this;
    for (const { pattern, handle } of rewrites) {
        if (pattern.test(url)) {
            console.log(`[REWRITE] ${url}`);
            const keys = ["response", "responseText"];
            keys.forEach(key => {
                const getter = Object.getOwnPropertyDescriptor(XMLHttpRequest.prototype, key).get;
                Object.defineProperty(target, key, {
                    get: () => {
                        const result = getter.call(target);
                        return handle(result) ?? result;
                    }
                });
            })
            break;
        }
    }
    return originalOpen.apply(target, arguments);
}

document.querySelector("video").play = () => {
    async function handleVideoPlayback() {
        try {
            const playinfo = JSON.parse(localStorage.getItem("@source"));
            if (!playinfo || !playinfo.data || !playinfo.data.dash) {
                console.error("Playinfo or dash data not found.");
                return;
            }

            const source = playinfo.data.dash;
            const video_url = source.video[0].baseUrl;
            const audio_url = source.audio[0].baseUrl;
            const url = "iplay://play/any";
            const video = new URL(url);
            const origin = new URL(window.location.href).origin;
            const http_option = {
                "demuxer-lavf-o": `headers=Referer:${origin}`,
                "http-header-fields": `Referer:${origin}`
            };
            const extra = {
                "Referer": origin
            };
            video.searchParams.set("option", JSON.stringify(http_option));
            video.searchParams.set("source", JSON.stringify({
                "video": video_url,
                "audio": audio_url,
                "extra": extra
            }));
            // for mobile: window.bridge.postMessage
            // for desktop: window.chrome.webview.postMessage
            window.chrome.webview.postMessage(JSON.stringify({
                "type": "play",
                "data": video.href
            }));
        } catch (error) {
            if (`${error}`.includes("postMessage")) {
                window.location.reload();
            }
        }
    }
    handleVideoPlayback();
}
```

把上面的代码粘贴到注入代码的输入框，确定，然后点击网页页面的播放器，这时候就会调用原生播放器
