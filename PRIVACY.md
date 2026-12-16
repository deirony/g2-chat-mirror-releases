# 개인정보 / Privacy

개발자는 어떤 정보도 수집하지 않습니다. 앱에는 계정, 로그인, 광고, 분석(사용 통계), 오류 보고 기능이 없습니다.
The developer collects no data. There are no accounts, ads, analytics or crash reporting.

## 앱이 다루는 정보 / What the app handles (on your phone)

| 정보 / Data | 쓰임 / Purpose | 어디로 / Where it goes |
|---|---|---|
| ChatGPT·Claude 앱 화면 글자 / Text on the ChatGPT·Claude screen | 안경에 표시 / Shown on the glasses | 폰 안 (Even 앱의 안경 앱으로만) / Stays on the phone |
| 선택한 메신저 알림 / Notifications of messengers you select | 안경에 표시, 답장 / Shown on the glasses, replies | 폰 안 / Stays on the phone |
| 안경 마이크 녹음 / Glasses microphone audio | 받아쓰기 / Speech to text | 기본: 폰 안 모델. "OpenAI" 선택 시 OpenAI로 전송 / On-phone model by default; sent to OpenAI only if you choose it |
| 마지막 녹음 파일 / Last recording | 진단 / Diagnostics | 폰의 다운로드 폴더 `g2-last-recording.wav` (다음 녹음이 덮어씀) / Downloads folder, overwritten each time |
| OpenAI API 키 / OpenAI API key | OpenAI 받아쓰기 / OpenAI transcription | 폰 안 앱 설정에만 저장 / Stored only in the app's settings |
| 진단 정보 / Diagnostics | 문제 해결 / Troubleshooting | "공유"를 누를 때만, 사용자가 고른 곳으로 / Only when you tap Share, to where you choose |

## 앱이 접속하는 곳 / Network connections

- `huggingface.co` — 음성 모델 받기 버튼을 눌렀을 때만 / only when you tap "Download speech model"
- `raw.githubusercontent.com` — 앱 업데이트 확인 버튼을 눌렀을 때만, 아무 정보도 보내지 않음 / only when you tap "Check for app update"; nothing is sent
- `api.openai.com` — 받아쓰기로 OpenAI를 쓸 때만 (OpenAI 개인정보 정책 적용) / only if you use OpenAI transcription (OpenAI's privacy policy applies)
- `127.0.0.1` — 같은 폰 안의 안경 앱과 연결 (폰 밖으로 나가지 않음) / local connection to the glasses app on the same phone

각 접속 대상 회사는 일반 웹사이트처럼 IP 주소 등 접속 기록을 남길 수 있습니다.
Like any website, these services may log your IP address.

## 주의 / Notes

- 진단 정보와 녹음에는 대화 내용이 들어 있을 수 있습니다. 공유하기 전에 확인하세요. / Diagnostics and recordings may contain conversation content.
- 앱을 지우면 설정, 키, 음성 모델이 함께 지워집니다. 다운로드 폴더의 녹음 파일은 직접 지우세요. / Uninstalling removes settings, the key and the model; delete the recording in Downloads yourself.
