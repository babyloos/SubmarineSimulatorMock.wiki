## 概要
- iOS向けのビルド方法について本記事でまとめる

## 参考URL
https://shibuya24.info/entry/unity-build-ios

## ビルド手順
- 参考URL
https://shibuya24.info/entry/unity-smartphone-project
1. ビルドプラットフォームをiOSへ切り替える
   - メニューFile > Build Settingsでビルド設定を開いてplatformをiOSへ変更
2. xcodeプロジェクトの書き出し
   - ビルド設定ダイアログのbuildをクリック
   - ※実機でなくシミュレータで動作確認を行う場合はtargetSDKをsimuratorに変更しないといけないかもしれない
   - ※UnityEditorが最新の状態でビルドしないとxcodeでのビルドに失敗することがある
https://qiita.com/_katsuma/items/0ce6a908da046080d892
3. Macでxcodeで書き出したXcodeプロジェクトを開く
4. アカウントの設定を行う
![image](https://github.com/user-attachments/assets/e3f49ccd-9a12-4e32-ad97-51ef95b971c7)
5. xcodeでビルドする

## 注意点
- xcodeでビルドを行うためにはストレージのある程度の空き容量が必要
- 以下を参考に空き容量を増やす
- https://qiita.com/eytyet/items/133dc9be14135b92c572
- Unityプロジェクトを外部ストレージに置いているとdllが含まれているとかでiOS向けビルドが行えない
   - xcodeプロジェクトの出力先も内部ストレージに出力する必要がある
