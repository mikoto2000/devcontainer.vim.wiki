# devcontainer.vim

## 開発メモ

### PowerShell でコンテナ起動から Vim の転送・実行・終了・コンテナ停止までやるとこうなる

```sh
> docker run -d --rm -v "$(pwd):/work" -v "$HOME/vimfiles:/root/.vim" --workdir /work --name devcontainer.vim golang:1.22.1-bookworm sh -c "sleep infinity"
e070d3c8904ea94e6bade2d4da0a13ee7bb89c7dbbdb526fd5a46cd40c80d70d
> docker cp C:\Users\mikoto\Downloads\Vim-v9.1.0181.glibc2.29-x86_64.AppImage e070d3c8904ea94e6bade2d4da0a13ee7bb89c7dbbdb526fd5a46cd40c80d70d:/
> docker exec e070d3c8904ea94e6bade2d4da0a13ee7bb89c7dbbdb526fd5a46cd40c80d70d sh -c "chmod +x /Vim-v9.1.0181.glibc2.29-x86_64.AppImage"
> docker exec -it e070d3c8904ea94e6bade2d4da0a13ee7bb89c7dbbdb526fd5a46cd40c80d70d sh -c "/Vim-v9.1.0181.glibc2.29-x86_64.AppImage --appimage-extract-and-run"
> docker stop e070d3c8904ea94e6bade2d4da0a13ee7bb89c7dbbdb526fd5a46cd40c80d70d
```
