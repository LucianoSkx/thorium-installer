<div align="center">

![banner](docs/assets/banner-v2.png)

# Thorium Browser — instalador para Arch / CachyOS

**O `.deb` oficial do upstream (gz83/thorium), reempacotado para Arch no GitHub Actions e instalado com `pacman -U`.**

[![licença](https://img.shields.io/badge/licença-MIT-blue.svg)](LICENSE)
[![shell](https://img.shields.io/badge/shell-bash-4E89B7.svg)](install.sh)
[![arch](https://img.shields.io/badge/arch-x86_64%20|%20aarch64%20|%20i686-1793D1.svg)]()
[![release](https://img.shields.io/github/v/release/LucianoSkx/thorium-installer?label=release)](https://github.com/LucianoSkx/thorium-installer/releases)

[⬇ Instalar](#instalar) · [🗑 Desinstalar](#desinstalar) · [⚙️ Opções](#opções) · [📦 Variantes](#variantes) · [🏗 Como funciona](#como-funciona)

</div>

---

## O que é

O [Thorium](https://github.com/gz83/thorium) é um fork do Chromium focado em
performance, com patchsets próprios e **uBlock Origin embutido**.

Este repositório **não reinventa a instalação**: o GitHub Actions baixa o `.deb`
oficial do upstream, reempacota para Arch com `makepkg` e publica o
`.pkg.tar.zst`. O instalador só baixa o pacote e roda `pacman -U`.

## 📥 Instalar

```bash
curl -fsSL https://raw.githubusercontent.com/LucianoSkx/thorium-installer/main/install.sh | bash
```

O script detecta a variante de CPU, baixa o pacote certo e instala. Pede a senha do
`sudo` uma vez.

<details>
<summary>Instalar a partir de um arquivo salvo</summary>

```bash
curl -fsSL https://raw.githubusercontent.com/LucianoSkx/thorium-installer/main/install.sh -o install.sh
sudo bash install.sh
```
</details>

## 🗑 Desinstalar

```bash
curl -fsSL https://raw.githubusercontent.com/LucianoSkx/thorium-installer/main/uninstall.sh | bash
```

> Remove o pacote via `pacman -Rns`. **Seu perfil (`~/.config/thorium`) é preservado.**

## ⚙️ Opções

| Flag | O que faz |
|---|---|
| `--version <ver>` | usa uma release específica (ex: `156.0.8078.28`) |
| `--local <pkg>` | instala a partir de um `.pkg.tar.zst` já baixado |
| `--uninstall` | remove o Thorium |
| `-h`, `--help` | mostra a ajuda |

Flags de execução: cada linha do `~/.config/thorium-flags.conf` vira uma flag do Chromium (linhas vazias e `#` comentários são ignorados). No primeiro start, uma checagem de CPU avisa (`notify-send`) se o build da CPU não é compatível.

### Dicas de flags (testadas em CachyOS + KDE Wayland + Radeon Polaris)

Cole em `~/.config/thorium-flags.conf` (uma flag por linha):

```bash
--ozone-platform=x11
--force-dark-mode
--ignore-gpu-blocklist
--enable-features=AcceleratedVideoEncoder,VaapiIgnoreDriverChecks
```

| Flag | Efeito comprovado |
|---|---|
| `--ozone-platform=x11` | Roda via XWayland: no 158 é o único modo com GPU acelerada em Polaris. No Wayland nativo (`--ozone-platform-hint=auto`) o processo de GPU crasheia 3× no boot e o Chromium desliga toda a aceleração (verificado: 0 crashes e WebGL ANGLE/OpenGL com `x11`; tudo software no Wayland) |
| `--force-dark-mode` | Escurece o conteúdo dos sites pelo Chromium puro |
| `--ignore-gpu-blocklist` ＋ `AcceleratedVideoEncoder,VaapiIgnoreDriverChecks` | Libera o encode VA-API/VCE que o Chromium bloqueia em Linux/AMD — `Video Encode: Hardware accelerated` (H264 até 4096×4096/30fps no RX 580). Decode segue de fábrica (H264 + HEVC Main10) |

> Confirmação de qualquer mudança: exporte `thorium://gpu` — `Rasterization: Hardware accelerated` + `GPU process crash count: 0`.

## 📦 Variantes

O instalador escolhe pelo seu processador.

| CPU / arch | asset (a versão muda a cada release) |
|---|---|
| AVX-512 | `thorium-browser_156.0.8078.28_AVX512.pkg.tar.zst` |
| AVX2 | `thorium-browser_156.0.8078.28_AVX2.pkg.tar.zst` |
| AVX | `thorium-browser_156.0.8078.28_AVX.pkg.tar.zst` |
| SSE4 | `thorium-browser_156.0.8078.28_SSE4.pkg.tar.zst` |
| SSE3 | `thorium-browser_156.0.8078.28_SSE3.pkg.tar.zst` |
| arm64 | `thorium-browser_156.0.8078.28_arm64.pkg.tar.zst` |
| i386 | `thorium-browser_156.0.8078.28_i386.pkg.tar.zst` |

Os nomes dos assets seguem o padrão do
[release original](https://github.com/gz83/thorium/releases/tag/M156.0.8078.28)
(`thorium-browser_<versão>_<variante>`).

## 🔗 Fonte original

Os pacotes vêm dos releases de [gz83/thorium](https://github.com/gz83/thorium/releases),
reempacotados com o PKGBUILD próprio deste repositório.

## 🏗 Como funciona

1. **GitHub Actions** (`.github/workflows/build.yml`) roda em container Arch:
   detecta a versão mais recente do upstream (gz83/thorium) que já tenha
   pacotes Linux (.deb), gera o PKGBUILD
   deste repositório apontando para o `.deb` dessa release e reempacota com
   `makepkg` → `.pkg.tar.zst`
2. O pacote vai para a [release](https://github.com/LucianoSkx/thorium-installer/releases)
3. `install.sh` baixa o `.pkg.tar.zst` da variante correta, confere o `SHA256SUMS`
   da release e roda `pacman -U`

O CI roda **todo dia às 6h UTC** apenas para checar: compila somente quando o
upstream ([gz83/thorium](https://github.com/gz83/thorium/releases)) publica uma
versão mais nova que a última release deste repositório. Para recompilar na
hora, rode o workflow manualmente (Actions → Build → Run workflow) passando a
tag da release, ou crie uma tag `v*`.

## 📄 Licença

MIT. O Thorium é um projeto independente — veja
[github.com/gz83/thorium](https://github.com/gz83/thorium).

---

<div align="center">
<sub>Feito para a comunidade Arch · fonte dos
<a href="https://github.com/gz83/thorium">`.deb` oficiais upstream</a></sub>
</div>
