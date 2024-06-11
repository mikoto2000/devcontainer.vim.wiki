# devcontainer.vim

## Getting Started

[devcontainer.vim v0.9.3 デモ - Ruby プロジェクト用に Dev Container 設定ファイルを作成して起動する - YouTube](https://www.youtube.com/watch?v=cpl2kkO3Ook)

## 開発メモ

### PowerShell でコンテナ起動から Vim の転送・実行・終了・コンテナ停止までやるとこうなる

```pwsh
$CONTAINER_ID=$(docker run -d --rm -v "$(pwd):/work" -v "$HOME/vimfiles:/root/.vim" --workdir /work --name devcontainer.vim golang:1.22.1-bookworm sh -c "sleep infinity")
docker cp C:\Users\mikoto\Downloads\Vim-v9.1.0181.glibc2.29-x86_64.AppImage ${CONTAINER_ID}:/
docker exec ${CONTAINER_ID} sh -c "chmod +x /Vim-v9.1.0181.glibc2.29-x86_64.AppImage"
docker exec -it ${CONTAINER_ID} sh -c "/Vim-v9.1.0181.glibc2.29-x86_64.AppImage --appimage-extract-and-run"
docker stop ${CONTAINER_ID}
```
