# PHONK TILES

퐁크 음악 리듬게임 (웹). index.html 하나로 동작.

- 퐁크 9곡 (Web Audio로 직접 합성): Midnight Drift, Favela Rush, Ghost Racer, Neon Slide, Cobra Drift, Thunder Lane, Sakura Drift, Inferno, Midnight Funk
- 밈 5곡: OIIA OIIA (oiia.mp3), Rush E (rushe.mp3), 멍청한 (sad.mp3, '야' 소리에 맞춘 채보), NEON - A2O LITE (neonpop.mp3), Rat Dance (ratdance.mp3)
- 캐롤: 징글벨(플루트 / 플루트&기타), Last Christmas 1절 · 2절 (carol_lastxmas.mp3 한 파일을 구간으로 나눔)
- 박자: mp3 곡은 실제 어택 시점(±1ms 보정)에 타일, 박자 격자 위 소리 우선 / 출력 지연은 getOutputTimestamp로 자동 반영 / 설정 > 싱크 맞추기로 기기별 보정
- Language: English (default), 한국어, 中文, 日本語 · Settings: language, effects on/off
- 조작: 곡을 누르고 4줄 / 6줄 선택, 패드가 빛날 때 터치, 롱타일은 끝까지 꾹 / PC는 4줄 D F J K, 6줄 S D F J K L
- 난이도 선택 없음: 곡마다 채보를 분석해 Lv.1~10 표시, 속도·싱크 자동
