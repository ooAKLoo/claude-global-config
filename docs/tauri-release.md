# Tauri 2 自动发版配置指南

为 Tauri 2 项目配置 GitHub Actions 三平台打包 + GitHub Release + 阿里云 OSS 分发。

---

## 前置条件

GitHub 账号 `ooAKLoo` 的以下仓库级 Secrets 需要配置（已在 blbl_anly、verboo-pc 上验证通过）：

| Secret | 用途 | 来源 |
|--------|------|------|
| `APPLE_CERTIFICATE_BASE64` | Apple 签名证书 (.p12 → base64) | `base64 -i 证书.p12 \| pbcopy` |
| `APPLE_CERTIFICATE_PASSWORD` | 证书密码 | Apple Developer |
| `APPLE_ID` | Apple 开发者邮箱 | Apple ID |
| `APPLE_APP_SPECIFIC_PASSWORD` | App 专用密码 | appleid.apple.com |
| `APPLE_TEAM_ID` | Team ID | Apple Developer |
| `OSS_ENDPOINT` | `oss-cn-shanghai.aliyuncs.com` | 阿里云 |
| `OSS_ACCESS_KEY_ID` | AK | 阿里云 RAM |
| `OSS_ACCESS_KEY_SECRET` | SK | 阿里云 RAM |
| `OSS_BUCKET` | `ooakloo` | 阿里云 OSS |

快速配置命令（用 gh CLI 从已有仓库复制值）：
```bash
# 如果本地有值，直接 pipe 进去
echo -n "VALUE" | gh secret set SECRET_NAME -R ooAKLoo/<repo>
```

---

## Workflow 模板

创建 `.github/workflows/release.yml`，触发条件 `push tag v*`。

**需要替换的占位符**（用 `{PLACEHOLDER}` 标记）：

| 占位符 | 说明 | 示例 |
|--------|------|------|
| `{PROJECT_DIR}` | 前端项目子目录（含 src-tauri） | `bilibili-analyzer-react` |
| `{APP_NAME}` | 应用名（与 tauri.conf.json 的 productName 一致） | `UPulse` |
| `{GITHUB_OWNER}` | GitHub 用户名 | `ooAKLoo` |
| `{GITHUB_REPO}` | 仓库名 | `blbl_anly` |
| `{OSS_DOMAIN}` | OSS Bucket 域名 | `ooakloo.oss-cn-shanghai.aliyuncs.com` |

```yaml
name: Build and Release

on:
  push:
    tags:
      - 'v*'

jobs:
  build-mac:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: {PROJECT_DIR}/package-lock.json

      - uses: dtolnay/rust-toolchain@stable

      - uses: swatinem/rust-cache@v2
        with:
          workspaces: {PROJECT_DIR}/src-tauri -> target

      - name: Install frontend dependencies
        working-directory: {PROJECT_DIR}
        run: npm ci

      - name: Import Code Signing Certificate
        env:
          CERTIFICATE_BASE64: ${{ secrets.APPLE_CERTIFICATE_BASE64 }}
          CERTIFICATE_PASSWORD: ${{ secrets.APPLE_CERTIFICATE_PASSWORD }}
        run: |
          KEYCHAIN_PATH=$RUNNER_TEMP/app-signing.keychain-db
          KEYCHAIN_PASSWORD=$(openssl rand -base64 32)
          security create-keychain -p "$KEYCHAIN_PASSWORD" "$KEYCHAIN_PATH"
          security set-keychain-settings -lut 21600 "$KEYCHAIN_PATH"
          security unlock-keychain -p "$KEYCHAIN_PASSWORD" "$KEYCHAIN_PATH"
          echo "$CERTIFICATE_BASE64" | base64 --decode > $RUNNER_TEMP/certificate.p12
          security import $RUNNER_TEMP/certificate.p12 -P "$CERTIFICATE_PASSWORD" -A -t cert -f pkcs12 -k "$KEYCHAIN_PATH"
          security list-keychain -d user -s "$KEYCHAIN_PATH"
          security set-key-partition-list -S apple-tool:,apple:,codesign: -s -k "$KEYCHAIN_PASSWORD" "$KEYCHAIN_PATH"

      - name: Build macOS (Tauri)
        uses: tauri-apps/tauri-action@v0
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          APPLE_CERTIFICATE: ${{ secrets.APPLE_CERTIFICATE_BASE64 }}
          APPLE_CERTIFICATE_PASSWORD: ${{ secrets.APPLE_CERTIFICATE_PASSWORD }}
          APPLE_SIGNING_IDENTITY: "Developer ID Application"
          APPLE_ID: ${{ secrets.APPLE_ID }}
          APPLE_PASSWORD: ${{ secrets.APPLE_APP_SPECIFIC_PASSWORD }}
          APPLE_TEAM_ID: ${{ secrets.APPLE_TEAM_ID }}
        with:
          projectPath: {PROJECT_DIR}

      - uses: actions/upload-artifact@v4
        with:
          name: mac-build
          path: {PROJECT_DIR}/src-tauri/target/release/bundle/dmg/*.dmg

  build-windows:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: {PROJECT_DIR}/package-lock.json

      - uses: dtolnay/rust-toolchain@stable

      - uses: swatinem/rust-cache@v2
        with:
          workspaces: {PROJECT_DIR}/src-tauri -> target

      - name: Install frontend dependencies
        working-directory: {PROJECT_DIR}
        run: npm ci

      - name: Build Windows (Tauri)
        uses: tauri-apps/tauri-action@v0
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          projectPath: {PROJECT_DIR}

      - uses: actions/upload-artifact@v4
        with:
          name: windows-build
          path: {PROJECT_DIR}/src-tauri/target/release/bundle/nsis/*.exe

  build-linux:
    runs-on: ubuntu-22.04
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: {PROJECT_DIR}/package-lock.json

      - uses: dtolnay/rust-toolchain@stable

      - uses: swatinem/rust-cache@v2
        with:
          workspaces: {PROJECT_DIR}/src-tauri -> target

      - name: Install system dependencies
        run: |
          sudo apt-get update
          sudo apt-get install -y \
            libwebkit2gtk-4.1-dev \
            libappindicator3-dev \
            librsvg2-dev \
            patchelf

      - name: Install frontend dependencies
        working-directory: {PROJECT_DIR}
        run: npm ci

      - name: Build Linux (Tauri)
        uses: tauri-apps/tauri-action@v0
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          projectPath: {PROJECT_DIR}

      - uses: actions/upload-artifact@v4
        with:
          name: linux-build
          path: |
            {PROJECT_DIR}/src-tauri/target/release/bundle/appimage/*.AppImage
            {PROJECT_DIR}/src-tauri/target/release/bundle/deb/*.deb

  release:
    needs: [build-mac, build-windows, build-linux]
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/download-artifact@v4
        with:
          path: artifacts

      - name: Flatten artifacts
        run: |
          mkdir -p upload
          find artifacts/ -type f \( \
            -name "*.exe" -o -name "*.dmg" -o \
            -name "*.AppImage" -o -name "*.deb" \
          \) -exec cp {} upload/ \;
          ls -lh upload/

      - name: Create Release
        uses: softprops/action-gh-release@v1
        with:
          files: upload/*
          generate_release_notes: true
          draft: false
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

      - name: Setup aliyun ossutil
        uses: manyuanrong/setup-ossutil@v3.0
        with:
          endpoint: ${{ secrets.OSS_ENDPOINT }}
          access-key-id: ${{ secrets.OSS_ACCESS_KEY_ID }}
          access-key-secret: ${{ secrets.OSS_ACCESS_KEY_SECRET }}

      - name: Generate download links
        run: |
          VERSION=${GITHUB_REF#refs/tags/}
          VERSION_NUM=${VERSION#v}
          OSS_BASE="https://{OSS_DOMAIN}/releases"
          GITHUB_BASE="https://github.com/{GITHUB_OWNER}/{GITHUB_REPO}/releases/download/${VERSION}"
          GITHUB_RELEASE="https://github.com/{GITHUB_OWNER}/{GITHUB_REPO}/releases/tag/${VERSION}"

          cat > upload/download.md << EOF
          # {APP_NAME} ${VERSION} 下载链接

          ---

          ## 中国用户（国内高速下载）

          **Windows:** ${OSS_BASE}/latest/{APP_NAME}_x64-setup.exe
          **macOS (Apple Silicon):** ${OSS_BASE}/latest/{APP_NAME}_aarch64.dmg
          **Linux (AppImage):** ${OSS_BASE}/latest/{APP_NAME}_amd64.AppImage
          **Linux (deb):** ${OSS_BASE}/latest/{APP_NAME}_amd64.deb

          ---

          ## International Users (GitHub Download)

          **Windows:** ${GITHUB_BASE}/{APP_NAME}_${VERSION_NUM}_x64-setup.exe
          **macOS (Apple Silicon):** ${GITHUB_BASE}/{APP_NAME}_${VERSION_NUM}_aarch64.dmg
          **Linux (AppImage):** ${GITHUB_BASE}/{APP_NAME}_${VERSION_NUM}_amd64.AppImage
          **Linux (deb):** ${GITHUB_BASE}/{APP_NAME}_${VERSION_NUM}_amd64.deb

          ---

          **GitHub Release:** ${GITHUB_RELEASE}
          **版本 / Version:** ${VERSION}
          EOF

          sed -i 's/^          //' upload/download.md
          cat upload/download.md

      - name: Upload versioned to OSS
        run: |
          VERSION=${GITHUB_REF#refs/tags/}
          ossutil cp -rf upload/ oss://${{ secrets.OSS_BUCKET }}/releases/${VERSION}/

      - name: Upload latest to OSS (version-free filenames)
        run: |
          VERSION_NUM=${GITHUB_REF#refs/tags/v}
          mkdir -p latest
          for f in upload/*; do
            filename=$(basename "$f")
            newname=$(echo "$filename" | sed "s/_${VERSION_NUM}//")
            cp "$f" "latest/$newname"
          done
          ls -lh latest/
          ossutil cp -rf latest/ oss://${{ secrets.OSS_BUCKET }}/releases/latest/
```

---

## tauri.conf.json bundle 配置

在 `bundle` 中添加平台配置：

```json
{
  "bundle": {
    "active": true,
    "targets": "all",
    "icon": ["icons/icon.icns", "icons/icon.ico", "icons/32x32.png", "icons/128x128.png", "icons/128x128@2x.png", "icons/icon.png"],
    "macOS": {
      "frameworks": [],
      "minimumSystemVersion": "10.15",
      "signingIdentity": "-",
      "entitlements": null
    },
    "windows": {
      "nsis": {
        "languages": ["SimpChinese", "English"],
        "displayLanguageSelector": true
      }
    },
    "linux": {
      "deb": { "depends": [] },
      "appimage": { "bundleMediaFramework": true }
    },
    "category": "Utility"
  }
}
```

---

## package.json 脚本

确保有 `tauri:build`：

```json
{
  "scripts": {
    "tauri": "tauri",
    "tauri:build": "tauri build"
  }
}
```

---

## 发版流程

```bash
# 1. 三处版本号保持一致：package.json / tauri.conf.json / Cargo.toml
# 2. commit + tag + push
git tag v1.0.0
git push origin master && git push origin v1.0.0
# 3. GitHub Actions 自动：三平台构建 → GitHub Release → 阿里云 OSS
```

---

## Secrets 快速配置

新仓库需要配 9 个 repo secrets（ooAKLoo 是个人账号，不支持 org secrets）：

```bash
# Apple 签名（值从 ~/.claude/docs 或本地证书获取）
base64 -i "/Users/yangdongju/Documents/证书.p12" | gh secret set APPLE_CERTIFICATE_BASE64 -R ooAKLoo/<repo>
gh secret set APPLE_CERTIFICATE_PASSWORD -R ooAKLoo/<repo>  # 102560Ydj
gh secret set APPLE_ID -R ooAKLoo/<repo>                    # yangdongjuooakloo@gmail.com
gh secret set APPLE_APP_SPECIFIC_PASSWORD -R ooAKLoo/<repo>  # kdql-gujf-jyto-zxyk
gh secret set APPLE_TEAM_ID -R ooAKLoo/<repo>               # 9YFT3H8S93

# 阿里云 OSS
gh secret set OSS_ENDPOINT -R ooAKLoo/<repo>          # oss-cn-shanghai.aliyuncs.com
gh secret set OSS_ACCESS_KEY_ID -R ooAKLoo/<repo>     # LTAI5t6ve5hJsmyaUHHReMhp
gh secret set OSS_ACCESS_KEY_SECRET -R ooAKLoo/<repo>  # (从阿里云 RAM 获取)
gh secret set OSS_BUCKET -R ooAKLoo/<repo>             # ooakloo
```
