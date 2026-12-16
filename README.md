# G2 Chat Mirror 설치 파일 / Downloads

> [!WARNING]
> **비공식 앱입니다. OpenAI·Anthropic·Even Realities와 무관합니다.** 이 앱은 ChatGPT·Claude 앱의 화면을 자동으로 읽고 입력하므로 **각 서비스 약관 위반 소지가 있고, 계정이 제한될 수 있습니다. 각자 책임으로 사용하세요.** 보증은 없습니다. 자세한 내용: [DISCLAIMER.md](DISCLAIMER.md) · [PRIVACY.md](PRIVACY.md)
>
> **Unofficial app, not affiliated with OpenAI, Anthropic or Even Realities.** It automates the ChatGPT and Claude apps, which **may violate their terms of service and could get your account restricted. Use at your own risk.** No warranty. See [DISCLAIMER.md](DISCLAIMER.md) and [PRIVACY.md](PRIVACY.md).

Even Realities G2 안경에 폰의 ChatGPT·Claude 대화를 띄우고 음성으로 답장하는 앱의 설치 파일입니다.
Installers for an app that mirrors your phone's ChatGPT or Claude conversation to Even Realities G2 glasses and lets you reply by voice.

| 파일 / File | 설명 / Description |
|---|---|
| [chat-mirror-0.6.0.apk](https://github.com/deirony/g2-chat-mirror-releases/raw/main/chat-mirror-0.6.0.apk) | 안드로이드 앱 (64비트 폰) / Android app (64-bit phones) |
| [g2-chat-mirror-0.3.0.ehpk](https://github.com/deirony/g2-chat-mirror-releases/raw/main/g2-chat-mirror-0.3.0.ehpk) | 안경 앱 (Even Hub) / Glasses app (Even Hub) |

언어 / Languages: 한국어, English, 日本語, 简体中文, 繁體中文, Español, Français, Deutsch, Português (폰 언어를 따름 / follows the phone language).
음성 받아쓰기는 폰 안에서 한국어·일본어·중국어·영어·광둥어를 처리합니다 (Speech to text runs on the phone for Korean, Japanese, Chinese, English and Cantonese).

## 공식 파일 확인 / Verify the official build

설치 파일은 **이 저장소에서만** 받으세요. 다른 곳에서 받은 APK는 수정된 악성 앱일 수 있습니다.
Download only from **this repository**. APKs from elsewhere may be tampered with.

공식 APK의 서명 인증서 SHA-256 / Signing certificate SHA-256 of official APKs:

```
ccd67fd69d4505d4c446704dd54194d70d8c40adb94811a4d637f7c898188a0a
```

`apksigner verify --print-certs chat-mirror-*.apk` 결과가 위 값과 다르면 설치하지 마세요. 앱 안 업데이트는 같은 서명일 때만 설치됩니다.
If `apksigner verify --print-certs` shows a different value, do not install it. In-app updates only install when the signature matches.

## 0.5.x 에서 옮겨 오기 / Moving from 0.5.x

0.6.0부터 앱 ID가 `io.github.deirony.chatmirror` 로 바뀌었고, Android 개발자 인증에 등록된 정식 키로 서명합니다. 폰에서는 **다른 앱**으로 보이므로 **예전 앱(G2 Mirror / Chat Mirror 0.5.x)을 먼저 지운 뒤** 새 APK를 설치하세요. 두 앱을 같이 두면 안경 연결이 충돌합니다. 설정(OpenAI 키, 접근성 허용, 음성 모델)은 새 앱에서 다시 해야 합니다.

From 0.6.0 the app ID is `io.github.deirony.chatmirror`, signed with the official key registered for Android developer verification. Your phone treats it as a **different app**: **uninstall the old 0.5.x app first**, then install the new APK. Keeping both breaks the glasses connection. Set up the app again (OpenAI key, accessibility, speech model).

## 업데이트 / Updates

앱의 **앱 업데이트 확인** 버튼으로 새 버전을 받습니다 (0.4.1 이상). 처음 한 번은 "이 출처 허용"을 켜야 합니다. 버튼을 누를 때만 확인하며 아무 정보도 보내지 않습니다.
Use **Check for app update** in the app (0.4.1+). It checks only when you tap it and sends nothing.

## 안전하게 쓰기 / Use safely

- 보내기 전에 받아쓴 글을 꼭 확인하세요. 메신저 답장은 되돌릴 수 없습니다. / Check the transcript before sending; messenger replies cannot be undone.
- 주머니 모드 동안 폰은 잠기지 않습니다. / The phone does not lock during pocket mode.
- 운전 중에는 쓰지 마세요. / Do not use while driving.
- 진단 정보에는 대화 내용이 들어 있습니다. / Diagnostics contain conversation content.

## 후원 / Support

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-deirony-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/deirony)

도움이 됐다면 [buymeacoffee.com/deirony](https://buymeacoffee.com/deirony)에서 개발자를 응원할 수 있습니다. 후원은 **개발자 응원을 위한 자발적인 선물**이며 앱 구매 대금이 아닙니다. **후원자 전용 기능, 우선 지원, 수정 약속, 환불은 없습니다.** 후원 여부와 관계없이 모두 같은 앱을 씁니다.

If this helped you, you can support the developer at [buymeacoffee.com/deirony](https://buymeacoffee.com/deirony). Donations are a voluntary gift, not a purchase: **no donor-only features, no priority support, no promised fixes, no refunds.**

## 권리자 요청 / Rights holders

OpenAI, Anthropic, Even Realities 등 권리자의 요청이 있으면 이 저장소의 파일을 수정하거나 내립니다. 이 저장소의 Issues나 소유자 프로필로 연락해 주세요.
On request from a rights holder, files here will be modified or removed. Please contact via Issues or the owner's profile.

## 라이선스 / License

[MIT](LICENSE). 소프트웨어는 "있는 그대로" 제공되며 개발자는 어떤 손해에도 책임지지 않습니다. / Provided "as is", without warranty.
