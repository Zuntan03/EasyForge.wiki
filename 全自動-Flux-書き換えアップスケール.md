新しい [Upscaler ControlNet](https://huggingface.co/jasperai/Flux.1-dev-Controlnet-Upscaler) とタイル別プロンプト生成による Flux Dev 書き換えアップスケールです。

Pony などの生成画像や、写真もアップスケールできます。

### Flux 生成画像のアップスケール例

|[imgsli で比較（ズームしてください）](https://imgsli.com/MzAxMTU2)|[imgsli で比較（ズームしてください）](https://imgsli.com/MzAxMTU3)|
|:-:|:-:|
|![](./ComfyUpscale/Shibuya1Mix.webp)|![](./ComfyUpscale/Shibuya2Mix.webp)|


### 写真のアップスケール例

[**imgsli で比較（ズームしてください）**](https://imgsli.com/MzAxMTUy)  
![](./ComfyUpscale/ShibuyaPhotoMix.webp)

## 使い方

1. `ComfyUI.bat` を実行して、メニューから `Flux/61-Flux書き換えアップスケール` を開きます。  
![](./ComfyUpscale/Menu.png)
2. `画像の読み込み` にアップスケールしたい画像を Drag & Drop などで読み込みます。  
![](./ComfyUpscale/LoadImg.png)
3. 画面右上の `Queue` でアップスケールします。
	<!-- - `タイルサイズ` を `2:1024` から `1:768` にすると、生成時間は倍増しますが高精細になります（`768` のタイルを `1024` に拡大しつつ書き換えます）。   -->
<!-- ![](./ComfyUpscale/Queue.png) -->


- 中断した後などに `Queue` でエラーが発生しても、再度 `Queue` すれば正常に動作する場合があります。
- VRAM が足りず Out of Memory エラーとなる場合は、`タイルサイズ` を `1:768` と `書き換え長辺` を `768` に設定します。  
![](./ComfyUpscale/Size768.webp)

## アップスケールのしくみ

1. `x4アップスケールモデル` で 4倍拡大した後に、`x4アップスケール後リサイズのスケール` 最終的な画像サイズまで縮小します。
   - 縮小しなくても問題ありませんが、`4 x 4` で 16倍の処理時間が掛かります。
2. 大きな画像はそのままでは書き換えられませんので、`1024 * 1024` のタイルに画像を分割します。
   - `タイルプレビュー` でタイルの分割状況を確認できます。
3. 各タイルのプロンプトを生成し、Flux で書き換え img2img します。
   - タイルの境界線が目立たないようにするため、[Upscaler ControlNet](https://huggingface.co/jasperai/Flux.1-dev-Controlnet-Upscaler) で元画像に寄せます。
4. 書き換えたタイルを拡大画像に書き戻して、保存します。

![](./ComfyUpscale/Grid.webp)

## アップスケールの差分一覧

![](./ComfyUpscale/Diff.webp)

## 元画像

生成画像のプロンプトは「`a photo of a lady in the shibuya city of tokyo.`」のみ。  

[うみゆきさんのノイズ付与 img2img で Flux Dev くっきり背景](https://x.com/umiyuki_ai/status/1839593798353228233) を [txt2img で生成した画像](https://x.com/Zuntan03/status/1839828868452274679) です。

|![](./ComfyUpscale/Shibuya1Orig.webp)|![](./ComfyUpscale/Shibuya2Orig.webp)|![](./ComfyUpscale/ShibuyaPhotoOrig.webp)<br>写真なのでワークフローなし|
|:-:|:-:|:-:|

## アップスケール画像

|![](./ComfyUpscale/Shibuya1.webp)|![](./ComfyUpscale/Shibuya2.webp)|![](./ComfyUpscale/ShibuyaPhoto.webp)|
|:-:|:-:|:-:|
