<p align="right"><b>한국어</b> · <a href="https://github.com/al8bright/al8bright/blob/main/README.en.md" lang="en">English</a></p>

# Ethan · 풀스택 개발자

임플란트 제조사에서 SW팀을 이끌며 주문·인사 시스템의 설계부터 개발과 운영까지 맡고 있습니다.
퇴근 후에는 대구 여행 웹진을 만들고, 가족 농장의 복숭아 직거래몰에서 주문 화면을 다듬습니다.

[개발 블로그](https://socialofpeach.com/) · [소개](https://socialofpeach.com/about) · [모션 실험실](https://socialofpeach.com/lab/motions)

## 초안 29편, 공개 글 0편

[**Taste of Daegu**](https://tasteofdaegu.com/) 첫 버전에는 추천 기능도, 알림도, 고객센터도 있었습니다. 그런데 여행자가 읽을 수 있는 글은 한 편도 없었습니다.

두 번째 버전에서 가장 먼저 만든 건 **한국어로 글을 쓰는 화면**이었습니다. 2주 뒤 웹진을 열었고, 첫날 특집 16편을 한국어·영어·일본어·중국어 번체로 공개했습니다.

[Next.js · FastAPI · PostgreSQL로 대구 여행 웹진을 다시 만든 과정](https://socialofpeach.com/posts/taste-of-daegu-from-idea-to-launch)

## 직접 써 볼 수 있는 프로젝트

- [**소셜 오브 복숭아 실험실**](https://socialofpeach.com/lab)에서 모션과 레이아웃을 눈으로 비교하고, 마음에 드는 예시의 이름과 설명을 AI 프롬프트로 복사할 수 있습니다.
- [**flask-starter**](https://github.com/al8bright/flask-starter)는 로그인과 관리 화면을 갖춘 Flask·PostgreSQL 템플릿입니다. 이 템플릿으로 만든 [관리자 데모](https://flask.socialofpeach.com/demo)에서 로그인 없이 공지를 쓰고 상단에 고정해 볼 수 있습니다.

## AI가 같은 결론을 내리면

[**hermes-slack**](https://github.com/al8bright/hermes-slack)에 Hermes Agent로 구성한 AI 에이전트 10명의 역할과 Slack 연동 방법을 공개했습니다.

네 에이전트가 Flask에서 FastAPI로 점진적으로 옮기자고 제안했습니다. 반론을 맡은 Oscar는 네 명 중 누구도 실제 코드나 트래픽을 확인하지 않았다고 지적했습니다. 팀은 [전환을 보류하고 성능부터 비교하기로 했습니다](https://github.com/al8bright/hermes-slack/blob/main/docs/02-kanban-workflow.md#견제가-실제로-작동했다).

Claude, Codex, agy에 제 블로그를 두 번씩 검토해 달라고 했습니다. [여섯 번 모두 나온 지적과 Claude만 발견한 문제](https://socialofpeach.com/posts/claude-codex-agy-site-analysis)를 직접 확인해 기록했습니다.

## 데스크톱 도구

- [**btterm**](https://github.com/al8bright/btterm) · SSH 클라이언트에서 Bash·Zsh 셸 통합을 켜고 `cd`로 이동하면 SFTP 패널도 같은 폴더를 엽니다.
- [**jamak_converter**](https://github.com/al8bright/jamak_converter) · 일본어 영상에서 한국어 자막을 만드는 앱을 개발 중입니다. 음성 인식과 번역은 기본적으로 내 PC에서 처리하고, 번역 모델만 바꾸면 저장된 음성 인식 결과를 재사용합니다.
- [**audio-converter**](https://github.com/al8bright/audio-converter) · MP3·M4A·OGG·FLAC·WAV 일괄 변환 전에 어떤 파일을 변환하고 어떤 파일을 그대로 복사할지 보여 줍니다.
- [**video-converter**](https://github.com/al8bright/video-converter) · NVIDIA CUDA·NVENC로 H.264 MP4를 만들고, GPU 가속에 실패하면 CPU로 전환합니다.
- [**utube-downloader**](https://github.com/al8bright/utube-downloader) · YouTube에서 음악을 검색하고 여러 곡을 골라 MP3·FLAC·MP4로 한꺼번에 저장합니다.

## 비공개 프로젝트에서 풀어 본 문제

세 프로젝트 모두 Python과 FastAPI로 서버를 만들고, React와 TypeScript로 화면을 구현했습니다.

- **복숭아 직거래몰**에서 품종마다 수확 시기가 달라 한 주문 안에서도 배송 건별로 출고일을 따로 지정할 수 있게 했습니다.
- **무인 네 컷 포토부스**에서 연결이 끊기면 사진을 브라우저에 저장하고 다시 연결되면 업로드를 재시도합니다. 손님은 QR 코드로 사진을 엽니다.
- **AI 업무일지**는 요약문에 원문에 없던 수치가 나오면 해당 항목을 ‘확인 필요’로 옮깁니다.

## 회사에서 만든 시스템

- **사내 협업** · 조직도 시각화, WebRTC 화상회의와 WebSocket 채팅, 여러 서비스에 한 번에 로그인하는 SSO를 구현했습니다.
- **법률 검색** · Gemini와 Vertex AI로 판례와 법률 자료를 검색해 근거와 함께 답하는 법률 도우미(RAG)를 만들었습니다.
- **인프라** · Proxmox 가상화 환경에 서버 이중화와 백업 체계를 구축했습니다.

<details>
<summary><b>경력</b></summary>
<br>

| 기간 | 회사 | 역할 |
|---|---|---|
| 2021.07 – 현재 | 임플란트 제조 기업 | SW팀 차장 · 팀장 |
| 2018.07 – 2021.07 | 공공 SI 전문 업체 | 사업본부 대리 · 웹 개발 |
| 2015.12 – 2018.03 | 설비 연구개발 업체 | 연구소 대리 · 소프트웨어 |
| 2012 – 2015 | 웹 에이전시 · 이커머스 스타트업 · IT 서비스 업체 | 웹 개발 |

</details>
