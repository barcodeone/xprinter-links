# xprinter-links

Xprinter 송장 프린터 설치 프로그램(`NativeInstaller`) 완료 화면의 **택배사 바로가기 중간 리다이렉트** 설정 저장소입니다.

## 링크 수정 방법
1. 이 저장소의 [`public/_redirects`](./public/_redirects) 파일을 클릭합니다.
2. 우측 상단 연필 아이콘(Edit)을 눌러 원하는 택배사의 URL만 수정합니다.
3. **Commit changes**를 누르면 Cloudflare Workers를 통해 약 10초 내로 자동 반영됩니다. (`.exe` 재배포 불필요)

## 등록된 경로
- `/cj` : CJ대한통운
- `/hanjin` : 한진택배
- `/lotte` : 롯데택배 (ALPS)
- `/logen` : 로젠택배
- `/post` : 우체국택배
- `/guide` : 택배사 설정 가이드
