使用 shell function k 作为 kubectl 的别名提高运维效率

1. 需要 kubectx，kubens，fzf 二进制

   - fzf 下载请参考[官网](https://github.com/junegunn/fzf)
   - [kubectx，kubens](https://github.com/ahmetb/kubectx) 可以使用 go install 下载

      ``` shell
      go install github.com/ahmetb/kubectx/cmd/kubectx@v0.9.4
      go install github.com/ahmetb/kubectx/cmd/kubens@v0.9.4
      ```

2. source 如下 profile 文件

   ```profile
   # 每个 shell session 独占一份 kubeconfig 副本，避免 kubectx/kubens 改动 ~/.kube/config 影响其它会话。
   # 子 shell 通过 EASY_K_SESSION_CONFIG 继承父 shell 的隔离副本；新顶层 shell 各自生成新副本。
   _easy_k_base="${HOME}/.kube/config"
   
   # 继承来的副本可能已失效：典型场景是 tmux server / 后台进程活得比启动它的父 shell 久，
   # 父 shell 退出时 trap 已把临时文件删掉。此时当作"没有副本"从 ~/.kube/config 重新复制，
   # 否则 KUBECONFIG 指向不存在的文件，kubectl 会静默表现为"没有任何集群"。
   if [[ -n "${EASY_K_SESSION_CONFIG:-}" && ! -r "${EASY_K_SESSION_CONFIG}" ]]; then
     unset EASY_K_SESSION_CONFIG KUBECONFIG
   fi
   
   if [[ -z "${EASY_K_SESSION_CONFIG:-}" ]]; then
     _easy_k_src="${KUBECONFIG:-${_easy_k_base}}"
     if [[ "${_easy_k_src}" == *:* ]]; then
       printf 'easy_k: KUBECONFIG 是多路径列表，无法整体复制，本会话不隔离: %s\n' "${_easy_k_src}" >&2
     elif [[ -r "${_easy_k_src}" ]]; then
       EASY_K_SESSION_CONFIG="$(mktemp -t kubeconfig.XXXXXX)"
       if cp "${_easy_k_src}" "${EASY_K_SESSION_CONFIG}"; then
         export KUBECONFIG="${EASY_K_SESSION_CONFIG}" EASY_K_SESSION_CONFIG
         trap 'rm -f "${EASY_K_SESSION_CONFIG}"' EXIT
       else
         rm -f "${EASY_K_SESSION_CONFIG}"; unset EASY_K_SESSION_CONFIG
       fi
     fi
     unset _easy_k_src
   fi
   
   if command -v kubectl >/dev/null 2>&1; then
     if [[ -n "${BASH_VERSION:-}" ]]; then
       _easy_k_comp="$(kubectl completion bash 2>/dev/null)"
       if [[ "${_easy_k_comp}" == *"bash completion V2 for kubectl"* ]]; then
         # 注意：不能用 source <(kubectl ...)。macOS 自带 bash 3.2 的进程替换是 FIFO，
         # source 不等外部命令写入就读到空内容（静默失败）；eval "$()" 则会等到 EOF。
         eval "${_easy_k_comp}"                                             # kubectl 本身的补全
         if command -v gsed >/dev/null 2>&1; then
           # k 是 shell function，补全需要直接调用 kubectl 获取结果：复制一份补全脚本、改名并硬编码 kubectl
           eval "$(printf '%s\n' "${_easy_k_comp}" \
             | gsed '/\s\b__start_kubectl\b\s/s/\bkubectl\b/k/g' \
             | gsed 's/_kubectl/_k_kubectl/g' \
             | gsed '/requestComp=/s/${words\[0\]}/kubectl/g')"
         else
           complete -o nospace -F __start_kubectl k                      # 退化为经 k 函数转发 __complete
         fi
       elif [[ -n "${_easy_k_comp}" ]]; then
         eval "${_easy_k_comp}"                                           # 旧版 V1
         complete -o nospace -F __start_kubectl k
       fi
       unset _easy_k_comp
     elif [[ -n "${ZSH_VERSION:-}" ]]; then
       # 注意：zsh 下必须在 compinit 之后 source 本文件，否则 compdef 不存在、补全静默不生效
       _easy_k_comp="$(kubectl completion zsh 2>/dev/null)"
       if [[ -n "${_easy_k_comp}" ]]; then
         eval "${_easy_k_comp}"                                           # kubectl 本身的补全
         if command -v gsed >/dev/null 2>&1; then
           eval "$(printf '%s\n' "${_easy_k_comp}" \
             | gsed '/\s\b_kubectl\b\s/s/\bkubectl\b/k/g' \
             | gsed 's/_kubectl/_k_kubectl/g' \
             | gsed '/requestComp=/s/${words\[1\]}/kubectl/g')"
         fi
       fi
       unset _easy_k_comp
     fi
   fi
   
   # 本会话内 kubectx / kubens / kubectl config set-* / aws eks update-kubeconfig 等都只写到临时副本。
   #   k c            列出/切换 context（kubectx）
   #   k              列出/切换 namespace（kubens）
   #   k save         把本会话副本写回 ~/.kube/config（会覆盖期间其它终端对它的修改）
   #   k reload       丢弃本会话改动，从 ~/.kube/config 重新复制（其它终端加了集群时用）
   #   k <其余>       透传给 kubectl
   k() {
     case "${1:-}" in
       c) shift
          if command -v kubectx >/dev/null 2>&1; then kubectx "$@"
          elif [[ $# -eq 0 ]]; then kubectl config get-contexts
          else kubectl config use-context "$@"; fi ;;
       save|reload)
          if [[ "${KUBECONFIG:-}" == "${_easy_k_base}" || -z "${EASY_K_SESSION_CONFIG:-}" ]]; then
            printf 'easy_k: 当前会话没有独立副本，无需 %s\n' "$1" >&2; return 1
          elif [[ "$1" == save ]]; then
            cp "$KUBECONFIG" "$_easy_k_base" && printf 'easy_k: 已写回 %s\n' "$_easy_k_base"
          else
            cp "$_easy_k_base" "$KUBECONFIG" && printf 'easy_k: 已从 %s 重新加载（本会话内的切换已丢弃）\n' "$_easy_k_base"
          fi ;;
       "") if command -v kubens >/dev/null 2>&1; then kubens
           else kubectl config get-contexts; fi ;;
       *)  kubectl "$@" ;;
     esac
   }
   
   ```

3. 可通过镜像安装集成包
   
   ``` shell
   mkdir -p ${HOME}/easy_kube && docker run --rm -v ${HOME}/easy_kube:/host/easy_kube believening/easy_kube:v0.1.6 cp easy_kube.tar.gz /host/easy_kube/
   pushd $HOME/easy_kube
   sudo chown $UID:$GID easy_kube.tar.gz
   tar -zxf easy_kube.tar.gz
   source init.sh
   popd
   rm -rf $HOME/easy_kube
   ```

4. dockerfile

    ``` Dockerfile
    FROM golang:alpine AS dependency

    ENV CGO_ENABLED=0
    ENV LDFLAGS='-extldflags -static -s -w'
    RUN go install -ldflags "${LDFLAGS}" github.com/ahmetb/kubectx/cmd/kubens@v0.9.4 && \
        go install -ldflags "${LDFLAGS}" github.com/ahmetb/kubectx/cmd/kubectx@v0.9.4 && \
        go install -ldflags "${LDFLAGS}" github.com/junegunn/fzf@0.34.0

    FROM alpine AS tar

    RUN apk add --no-cache tar
    COPY --from=dependency /go/bin /easy_kube/bin
    ADD easy_k /easy_kube/easy_k
    ADD init.sh /easy_kube/init.sh
    RUN tar -zcf /easy_kube.tar.gz --owner=0 --group=0 -C /easy_kube .

    FROM bash

    COPY --from=tar /easy_kube.tar.gz /easy_kube.tar.gz
    ```

5. init.sh
   
   ``` shell
   #!/bin/bash
   
   if [ ! -d $HOME/bin ]; then
     mkdir $HOME/bin
   fi

   for binary in kubectx kubens fzf; do
     if ! which ${binary} >/dev/null 2>&1; then
       cp ./bin/${binary} $HOME/bin/
     fi
   done

   if [[ -n "${BASH_VERSION}" ]]; then
     sed -i '/source $HOME\/\.easy_k\.profile/d' $HOME/.bash_profile $HOME/.profile >/dev/null 2>&1
     cp ./easy_k $HOME/.easy_k.profile
     if [ -e $HOME/.bash_profile ]; then
       echo 'source $HOME/.easy_k.profile' >> $HOME/.bash_profile
     else
       echo 'source $HOME/.easy_k.profile' >> $HOME/.profile
     fi
   elif [[ -n "${ZSH_VERSION}" ]]; then
     sed -i '/source $HOME\/\.easy_k\.profile/d' $HOME/.zshrc $HOME/.profile >/dev/null 2>&1
     echo 'source $HOME/.easy_k.profile' >> $HOME/.zshrc
   fi

   source $HOME/.easy_k.profile
   ```


6. mac os
   
  - 可以直接使用 brew 安装 kubectl, kubectx, kubens, fzf 等。
  - profile 中的 sed 可能需要换成 gsed。
