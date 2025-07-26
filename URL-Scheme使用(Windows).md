```js
(() => {
    async function handleVideoPlayback() {
        try {
            const video_url = "https://download.blender.org/peach/bigbuckbunny_movies/big_buck_bunny_1080p_h264.mov"
            const audio_url = video_url;
            const url = "iplay://play/any";
            const video = new URL(url);
            const origin = new URL(window.location.href).origin;
            const http_option = {};
            const extra = {};
            video.searchParams.set("option", JSON.stringify(http_option));
            video.searchParams.set("source", JSON.stringify({
                "video": video_url,
                "audio": audio_url,
                "extra": extra
            }));
            console.log(video.href);
            window.open(video.href);
        } catch (error) {
            console.error("Error handling video playback:", error);
        }
    }
    handleVideoPlayback();
})()
```
直接在浏览器地址栏打开
`iplay://play/any?option=%7B%7D&source=%7B%22video%22%3A%22https%3A%2F%2Fdownload.blender.org%2Fpeach%2Fbigbuckbunny_movies%2Fbig_buck_bunny_1080p_h264.mov%22%2C%22audio%22%3A%22https%3A%2F%2Fdownload.blender.org%2Fpeach%2Fbigbuckbunny_movies%2Fbig_buck_bunny_1080p_h264.mov%22%2C%22extra%22%3A%7B%7D%7D`

[调用](iplay://play/any?option=%7B%7D&source=%7B%22video%22%3A%22https%3A%2F%2Fdownload.blender.org%2Fpeach%2Fbigbuckbunny_movies%2Fbig_buck_bunny_1080p_h264.mov%22%2C%22audio%22%3A%22https%3A%2F%2Fdownload.blender.org%2Fpeach%2Fbigbuckbunny_movies%2Fbig_buck_bunny_1080p_h264.mov%22%2C%22extra%22%3A%7B%7D%7D)