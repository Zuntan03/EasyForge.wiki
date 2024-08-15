
## EasyForge のインストール

1. [EasyForgeInstaller.bat](https://github.com/Zuntan03/EasyForge/raw/main/setup/install/EasyForgeInstaller.bat?ver=1) を右クリックから保存して、インストール先のフォルダで実行します。
	- **`WindowsによってPCが保護されました` と表示されたら、`詳細表示` から `実行` します。**

### インストールのトラブルシューティング

- アバストなどのウィルスチェックソフトが有効だと、インストールに失敗する場合があります。
- Windows PC の管理者権限がないと、インストールに失敗する場合があります。
- VPN を利用していると、インストールに失敗する場合があります。
- プロキシ環境でインストールに失敗する場合は、[Git for Windows](https://gitforwindows.org/) と [Python 3.10.6](https://www.python.org/ftp/python/3.10.6/python-3.10.6-amd64.exe)(または 3.10.x) を [パスを通してインストール](https://github.com/Zuntan03/SdWebUiTutorial/blob/main/_/doc/SdWebUiInstall/SdWebUiInstall.md#git-for-windows-%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB) して、EasyForge を再インストールします。

## 既存の画像生成環境のモデルや LoRA を利用する

**EasyForge を Flux 専用の画像生成環境とする場合は、この手順をスキップしてください。**  
**SDXL の画像生成なら [EasySdxlWebUi](https://github.com/Zuntan03/EasySdxlWebUi) などの既存の画像生成環境がオススメです。**

EasyForge で既存の画像生成環境（既存環境）のモデルや LoRA を利用する方法には、リンクと参照の 2種類があります。  

リンクは EasyForge のモデルや LoRA のフォルダ自体を、既存環境のモデルや LoRA のフォルダに置き換えます。  
EasyForge 上で既存環境と同じようにモデルや LoRA 扱えますが、Flux 用のモデルや LoRA を既存環境側に保存することになります。

参照は EasyForge のモデルや LoRA のフォルダの中に、既存環境のモデルや LoRA を参照するフォルダを新たに追加します。
EasyForge 上では既存環境のモデルや LoRA はサブフォルダに入っている扱いになりますが、Flux 用のモデルや LoRA を EasyForge 側に分離して保存できます。

### [EasySdxlWebUi](https://github.com/Zuntan03/EasySdxlWebUi) をご利用の場合

1. EasySdxlWebUi のインストール先フォルダ（`SdxlWebUi-forge.bat` ファイルがあるフォルダ）を、以下の bat にドラッグ＆ドロップします。
	- リンクするなら `setup/Link-EasySdxlWebUi.bat`
	- 参照するなら `setup/Ref-EasySdxlWebUi.bat`

### [A1111](https://github.com/AUTOMATIC1111/stable-diffusion-webui) や [Forge 安定版](https://github.com/lllyasviel/stable-diffusion-webui-forge/discussions/849)をご利用の場合

1. インストール先フォルダ（`stable-diffusion-webui` や `stable-diffusion-webui-forge`）を、以下の bat にドラッグ＆ドロップします。
	- リンクするなら `setup/Link-stable-diffusion-webui.bat`
	- 参照するなら `setup/Ref-stable-diffusion-webui.bat`

### その他の画像生成環境をご利用の場合

1. モデルや LoRA が入っている種類別のフォルダを、それぞれ以下の bat にドラッグ＆ドロップします。
	- リンクするなら `setup/link/Link-（フォルダ種別）.bat`
	- 参照するなら `setup/ref/Ref-（フォルダ種別）.bat`
	- 例）  
	モデルファイルのあるフォルダなら `setup/link/Link-Stable-diffusion.bat` や `setup/ref/Ref-Stable-diffusion.bat`、Lora ファイルの有るフォルダなら `setup/link/Link-Lora.bat` や `setup/ref/Ref-Lora.bat` にドラッグ＆ドロップします。

### リンクと参照の TIPS

- **参照したフォルダの名前が長くて UI に収まらない場合は、参照しているフォルダの名前を 1~3文字の短い名前に変更してください。**
- リンク先にフォルダが存在していた場合は、フォルダ名に日時を追加してバックアップしています。
	- リンク前にモデルや LoRA を保存していた場合は、バックアップから移動してください。

## モデルや LoRA のダウンロード

既存環境のモデルや LoRA をリンクして利用する場合は、ダウンロード前にリンクを済ませてください。

1. Flux や SDXL を利用するための最低限のファイルを `download/Flux-Minimum.bat` や `download/Sdxl-Minimum.bat` でダウンロードします。
1. **`Forge.bat` で EasyForge を起動して、`Settings`-`Civitai Helper` の `API key for authenticating with Civitai.` に Civitai の API キーを貼り付けて `Apply settings` します。**
	- API キーの取得方法は [こちら](https://github.com/zixaphir/Stable-Diffusion-Webui-Civitai-Helper/wiki/Civitai-API-Key)、API キーを取得できるアカウントページは[こちら](https://civitai.com/user/account)（下から 2番目の `API Keys`）。  
	![](./setup/CivitaiApiKey.png)
1. Flux や SDXL を利用するためのオススメファイルを `download/Flux-Recommended.bat` や `download/Sdxl-Recommended.bat` でダウンロードします。
1. EasyForge の `Civitai Helper` で `Scan Models for Civitai`-`Scan` すると、Civitai にあるモデルや LoRA のアイコン画像やトリガーワードなどのメタ情報をダウンロードします。

###  ダウンロードのトラブルシューティング

- [aira2](https://aria2.github.io/) による高速ダウンロードが失敗する場合は、`setup/download/Aria-UseCurl.bat` で低速だが互換性の高い curl でのダウンロードに切り替えます。
	- curl でのダウンロードから aria2 でのダウンロードに戻すには、`setup/download/Aria-UseAria.bat` を実行します。

## EasyForge の初期設定

好みに合わせて初期設定をします。

- UI の日本語化は `Settings`-`User Interface`-`Localization` を `ja_JP` にして、`Apply settings` と `Reload UI` です。
- Forge 起動時の UI の値・状態は、`Settings`-`Defaults` の `View changes` で変更を確認して、`Apply` で保存できます。
	- `Settings` 左上の絞り込み欄に `'v` と入力すると、簡単にアクセスできます。

## EasyForge の更新

1. `Update.bat` で EasyForge を更新します。
	- 通常は venv を削除する必要はありませんので、`n` を入力してください。
	- アップデート中にエラーが起きたら、もう一度 `Update.bat` を実行してみてください。

### 更新のトラブルシューティング

1. EasyForge の動作がおかしい場合は、`Update.bat` を再実行して `y` で venv を削除してみてください。
1. 正常に更新できない場合は、別のフォルダに EasyForge を新規インストールして、正しく動作するかを確認してみてください。

<!-- 次のステップ -->