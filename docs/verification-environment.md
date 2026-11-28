# Azahar 検証環境メモ（このフォークの使い方）

このフォーク（venetia403/azahar）は、セーブエディタの検証環境として Azahar を
Windows 向けにビルドし直すためのものです。本体への変更は加えていません。

## Windows ビルド

- ワークフロー: `.github/workflows/build-windows.yml`（手動実行専用）
  - 公式 CI（`build.yml`）は push のたびに全プラットフォームをビルドするため、
    このフォークでは Windows (MSVC) ジョブだけを切り出したこちらを使う。
  - 公式 `build.yml` は push で走り始めるので、不要なら即キャンセルする。
- 成果物: Actions の Artifact `windows-msvc`（Azahar 本体一式の zip）。
- ビルド手順の中身は公式 `.ci/win-msvc.sh` そのまま
  （CMake + Ninja + MSVC、FFmpeg は vcpkg で事前ビルド）。

## セーブデータの置き場所

- Azahar のユーザーフォルダ（Windows では定番の配置として
  `%APPDATA%\Azahar` 配下。ポータブル配置の場合は exe 隣の `user` フォルダ）。
- ゲームごとのセーブは `sdmc/Nintendo 3DS/<ID0>/<ID1>/title/<titleID上位>/<titleID下位>/data/`
  配下に置かれる。実機の SD カードと同じレイアウト。
- 実機（Checkpoint / JKSM 等）で吸い出したセーブは、タイトル ID が一致すれば
  そのまま対応フォルダへ置いて Azahar で起動確認できる。逆も同様で、
  Azahar 上で編集済みセーブが読めれば、実機でも読める見込みが高い
  （セーブ形式は実機と共通）。

## .3dsx の実行

- Homebrew Launcher 経由、または Azahar のファイルメニューから
  .3dsx を直接開いて実行できる。自作ソフトの動作確認はこの経路で行う。

## 注意（できないこと）

- CTRPF の .3gx プラグインは Luma 実機の仕組みに依存するため、
  Azahar では動作しない。プラグインの検証は引き続き実機で行う。
- ゲームの ROM / セーブデータそのものはこのリポジトリに含めない
  （各自の環境で用意する）。
