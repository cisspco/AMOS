# AMOS IOC Snapshot — 2026-12-28 UTC

## 수집 상태
- 페치 성공: https://microsoft.com/en-us/security/blog/2026/08/05/macos-clickfix-campaign-learned-hide (17개 도메인 모두 기존 검증 목록에 존재; 보고서는 개별 IOC를 AMOS에 특정 귀속하지 않고 AMOS/MacSync 캠페인으로 서술)
- 페치 차단(EGRESS_BLOCKED): unit42.paloaltonetworks.com, isc.sans.edu, socprime.com, www.sophos.com (ENOTFOUND — 세션 네트워크 허용 목록에 추가 필요)
- 검증된 IOC: 162개 (도메인 148 + IP 9 + SHA-256 5) / 미검증 IOC: 81개 (도메인 46 + IP 29 + SHA-256 4 + MD5 2)
- 비고(2026-12-28): 신규 검색 스니펫 IOC velvet-otter-glagceis[.]life 1건 추가(미검증). 12월 신규 벤더 보고서 없음(최신 2026-08). Microsoft 2026-08-05 보고서 재페치 성공 — 17개 도메인은 개별 AMOS 귀속 없이 AMOS/MacSync 캠페인 수준 서술(기존 검증 목록 유지). 🔥 없음.
- 비고(이전): 검색 스니펫의 IOC (188[.]166[.]78[.]138, 161[.]35[.]146[.]120, getmacouscloud[.]com, 91[.]92[.]242[.]30, 45[.]94[.]47[.]204, foqguzz, barbermoo[.]today)는 모두 기존 목록에 존재. 12월 신규 보고서 없음(최신 자료 2026-08). 🔥 없음.

## 활성 C2 도메인 (검증: 148 / 미검증: 46)
- 0x666[.]info — AMOS 스크립트 캠페인 C2 (Microsoft 2026-05-06)
- aforvm[.]com — AMOS 봇 지속성/실행 도메인 (Microsoft 2026-05-06)
- ai.foqguzz[.]com — AMOS C2 서브도메인, 비서명 디스크 이미지 전달 (Microsoft 2026-02-02)
- alli-ai[.]pro — AMOS 가짜 AI 도구 설치 페이지, CAPTCHA 후 리디렉션 (Microsoft 2026-02-02)
- apple-mac-fix-hidden.medium[.]com — AMOS ClickFix 배포 사이트 (Medium 서브도메인 악용) (Microsoft 2026-05-06)
- apexharvestor[.]digital — AMOS 스크립트 캠페인 전달 도메인 (Microsoft 2026-05-06)
- applefilevault[.]com — ClickFix 전달 도메인 (Microsoft 2026-08-05)
- apricotfilepoint[.]com — ClickFix 전달 도메인 (Microsoft 2026-08-05)
- arkypc[.]com — AMOS 헬퍼 캠페인 전달 도메인 (Microsoft 2026-05-06)
- avafex[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- avipstudios[.]com — AMOS 유출 엔드포인트 (/contact) (Microsoft 2026-05-06)
- bananafastfile[.]com — ClickFix 전달 도메인 (Microsoft 2026-08-05)
- bankafolder[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- beltoxer[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- benefasts-fhgs2[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- beransraol[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- bigbossbro777[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- bintail[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- biopranica[.]com — AMOS 헬퍼 캠페인 전달 도메인 (Microsoft 2026-05-06)
- boosterjuices[.]com — AMOS 헬퍼 캠페인 전달 도메인 (Microsoft 2026-05-06)
- boso6ka[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- bulletproofdomai2n[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- cauterizespray[.]icu — AMOS 스크립트 캠페인 전달 도메인 (Microsoft 2026-05-06)
- claudecodedoc.squarespace[.]com — AMOS ClickFix 배포 사이트 (Squarespace 악용) (Microsoft 2026-05-06)
- cleanmymacos[.]org — AMOS 가짜 macOS 정리 유틸리티 ClickFix 배포 페이지 (Microsoft 2026-05-06)
- cloudfilebridge[.]com — ClickFix 전달 도메인 (Microsoft 2026-08-05)
- cloudsendhub[.]com — ClickFix 전달 도메인 (Microsoft 2026-08-05)
- coco-fun2[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- coco2-hram[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- contatoplus[.]com — AMOS 헬퍼 캠페인 전달 도메인 (Microsoft 2026-05-06)
- datasphere.us[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- day.foqguzz[.]com — AMOS C2 서버 서브도메인 (Microsoft 2026-02-02)
- degassing-mould[.]digital — AMOS 스크립트 캠페인 전달 도메인 (Microsoft 2026-05-06)
- dialerformac[.]com — AMOS 가짜 macOS 앱 배포 도메인 (Microsoft 2026-05-06)
- do2wers[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- domenpozh[.]net — AMOS ClickFix 배포 사이트 (Microsoft 2026-05-06)
- doqeers[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- dryvecar[.]com — AMOS 헬퍼 캠페인 전달 도메인 (Microsoft 2026-05-06)
- ejecen[.]com — AMOS 헬퍼 캠페인 전달 도메인 (Microsoft 2026-05-06)
- enslaveculprit[.]digital — AMOS 스크립트 캠페인 전달 도메인 (Microsoft 2026-05-06)
- famiode[.]com — AMOS 헬퍼 캠페인 전달 도메인 (Microsoft 2026-05-06)
- fastfilenext[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- filecedarwallet[.]online — ClickFix 전달 도메인 (Microsoft 2026-08-05)
- filecopperbasket[.]sbs — ClickFix 전달 도메인 (Microsoft 2026-08-05)
- filecrimsonsignal[.]online — ClickFix 전달 도메인 (Microsoft 2026-08-05)
- filefastdata[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- filemarblegarden[.]sbs — ClickFix 전달 도메인 (Microsoft 2026-08-05)
- fileoceanhammer[.]sbs — ClickFix 전달 도메인 (Microsoft 2026-08-05)
- filerubyfolder[.]sbs — ClickFix 전달 도메인 (Microsoft 2026-08-05)
- filevelvettractor[.]sbs — ClickFix 전달 도메인 (Microsoft 2026-08-05)
- ftduk[.]com — AMOS 헬퍼 캠페인 전달 도메인 (Microsoft 2026-05-06)
- futampako[.]com — AMOS 업데이트 캠페인 인프라 (Microsoft 2026-05-06)
- hacelu[.]com — AMOS 헬퍼 캠페인 전달 도메인 (Microsoft 2026-05-06)
- haploadpin[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- hello-brothers777[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- hilofet[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- hitkrul[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- honestly[.]ink — AMOS 스크립트 캠페인 C2 (Microsoft 2026-05-06)
- isgilan[.]com — AMOS 헬퍼 캠페인 전달 도메인 (Microsoft 2026-05-06)
- jihiz[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- joeyapple[.]com — AMOS 업데이트 캠페인 인프라 (Microsoft 2026-05-06)
- joytion[.]com — AMOS 유출 엔드포인트 (/contact) (Microsoft 2026-05-06)
- jpbassin[.]com — AMOS 헬퍼 캠페인 전달 도메인 (Microsoft 2026-05-06)
- kayeart[.]com — AMOS 헬퍼 캠페인 전달 도메인 (Microsoft 2026-05-06)
- kcbps[.]com — AMOS 헬퍼 캠페인 전달 도메인 (Microsoft 2026-05-06)
- kofeynayagush[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- korovkamu[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- laislivon[.]com — AMOS 유출 엔드포인트 (/contact) (Microsoft 2026-05-06)
- lakhov[.]com — AMOS 유출 엔드포인트 (/contact) (Microsoft 2026-05-06)
- lbarticle[.]com — AMOS 업데이트 캠페인 인프라 (Microsoft 2026-05-06)
- lemonfilewave[.]com — ClickFix 전달 도메인 (Microsoft 2026-08-05)
- limefilescope[.]com — ClickFix 전달 도메인 (Microsoft 2026-08-05)
- mac-storage-guide.squarespace[.]com — AMOS ClickFix 배포 사이트 (Squarespace 악용) (Microsoft 2026-05-06)
- macclean.craft[.]me — AMOS ClickFix 배포 사이트 (Craft 플랫폼 악용) (Microsoft 2026-05-06)
- macos-disk-space.medium[.]com — AMOS ClickFix 배포 사이트 (Medium 서브도메인 악용) (Microsoft 2026-05-06)
- malext[.]com — AMOS 봇 지속성/실행 도메인 (Microsoft 2026-05-06)
- malkim[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- mangocloudfile[.]com — ClickFix 전달 도메인 (Microsoft 2026-08-05)
- medoviypirog[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- mentaorb[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- metlafounder[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- metramon[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- metrikcs[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- miappl[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- mikulatur[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- milbiorb[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- molokotarelka[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- mpasvw[.]com — AMOS 유출 엔드포인트 (/contact) (Microsoft 2026-05-06)
- nibelined[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- nitlebuf[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- octopixeldate[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- octopox[.]com — AMOS 헬퍼/업데이트 캠페인 전달 도메인 (Microsoft 2026-05-06)
- orangesmartfile[.]com — ClickFix 전달 도메인 (Microsoft 2026-08-05)
- ouilov[.]com — AMOS 봇 지속성/실행 도메인 (Microsoft 2026-05-06)
- paralegalmustang[.]icu — AMOS 스크립트 캠페인 전달 도메인 (Microsoft 2026-05-06)
- peloetwq71[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- pelorso90la[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- pepepupuchek13[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- perewoisbb0[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- persaniusdimonica8[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- pewqpeee888[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- pewweepor092[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- pilautfile[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- pipipoopochek6[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- pissispissman[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- pla7ina[.]cfd — AMOS 스크립트 캠페인 C2 (Microsoft 2026-05-06)
- play67[.]cc — AMOS 스크립트 캠페인 C2 (Microsoft 2026-05-06)
- poeooeowwo777[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- ptrei[.]com — AMOS 헬퍼 캠페인 전달 도메인 (Microsoft 2026-05-06)
- quantumdataserver5[.]homes — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- rapidfilevault4[.]cyou — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- rapidfilevault4[.]sbs — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- rapidfilevault5[.]sbs — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- rawmrk[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- raxelpak[.]com — AMOS 헬퍼 캠페인 전달 도메인 (Microsoft 2026-05-06)
- raytherrien[.]com — AMOS 업데이트 캠페인 인프라 (Microsoft 2026-05-06)
- reachnv[.]com — AMOS 업데이트 캠페인 인프라 (Microsoft 2026-05-06)
- rebidy[.]com — AMOS 봇 지속성/실행 도메인 (Microsoft 2026-05-06)
- reews09weersus[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- repqoow77wiqi[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- res2erch-sl0ut[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- res2erch-sl2ut[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- resilientlimb[.]icu — AMOS 스크립트 캠페인 전달 도메인 (Microsoft 2026-05-06)
- rhymbil[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- round5on[.]digital — AMOS 스크립트 캠페인 전달 도메인 (Microsoft 2026-05-06)
- rvdownloads[.]com — AMOS 헬퍼 캠페인 전달 도메인 (Microsoft 2026-05-06)
- saramoftah[.]com — AMOS 헬퍼 캠페인 전달 도메인 (Microsoft 2026-05-06)
- seagalnssteavens[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- stclegion[.]com — AMOS 헬퍼 캠페인 전달 도메인 (Microsoft 2026-05-06)
- stinarosen[.]com — AMOS 헬퍼 캠페인 전달 도메인 (Microsoft 2026-05-06)
- swift-sh[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- syncdatavault[.]com — ClickFix 전달 도메인 (Microsoft 2026-08-05)
- terafolt[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- thickentributary[.]digital — AMOS 스크립트 캠페인 전달 도메인 (Microsoft 2026-05-06)
- tmcnex[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- trehlub[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- uk176video[.]live — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- us41web[.]live — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- vagturk[.]com — AMOS 업데이트 캠페인 인프라 (Microsoft 2026-05-06)
- vcopp[.]com — AMOS 헬퍼 캠페인 전달 도메인 (Microsoft 2026-05-06)
- we2luck[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- wewannaliveinpice[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- wewannaliveinpicede[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)
- woupp[.]com — AMOS 헬퍼 캠페인 전달 도메인 (Microsoft 2026-05-06)
- wriconsult[.]com — AMOS 헬퍼 캠페인 전달 도메인 (Microsoft 2026-05-06)
- wusetail[.]com — AMOS 봇 지속성/실행 도메인 (Microsoft 2026-05-06)
- xeebii[.]com — AMOS 헬퍼 캠페인 전달 도메인 (Microsoft 2026-05-06)
- yablochnisok[.]com — AMOS 로더 캠페인 전달 도메인 (Microsoft 2026-05-06)

- barbermoo[.]today ⚠️ (미검증) — ThreatFox AMOS C2, 2025-12-31~2026-01-08 (검색 스니펫)
- velvet-otter-glagceis[.]life ⚠️ (미검증) — SANS "Macfinger" ClickFix 트래픽 도메인, 최종 페이로드 AMOS 변종 (SANS ISC 검색 스니펫)

## 활성 C2 IP (검증: 9 / 미검증: 29)
- 38.244.158[.]56 — AMOS C2 유출 서버 (/contact 엔드포인트) (Microsoft 2026-05-06)
- 38.244.158[.]103 — AMOS C2 유출 서버 (/contact 엔드포인트) (Microsoft 2026-05-06)
- 45.94.47[.]204 — AMOS 헬퍼 캠페인 봇 통신 C2 (Microsoft 2026-05-06)
- 92.246.136[.]14 — AMOS C2, 2차 하드코딩 폴백 IP (Microsoft 2026-05-06)
- 95.85.251[.]177 — AMOS 스크립트 캠페인 C2 서버 (Microsoft 2026-05-06)
- 138.124.93[.]32 — AMOS C2 유출 서버 (/contact 엔드포인트) (Microsoft 2026-05-06)
- 168.100.9[.]122 — AMOS C2 유출 서버 (/contact 엔드포인트) (Microsoft 2026-05-06)
- 199.217.98[.]33 — AMOS C2 유출 서버 (/contact 엔드포인트) (Microsoft 2026-05-06)
- 217.119.139[.]117 — AMOS C2 서버, alli-ai[.]pro 캠페인 (Microsoft 2026-02-02)
- 5.42.65[.]10 ⚠️ (미검증) — AMOS C2 IP (Ransom-ISAC 검색 스니펫)
- 5.42.65[.]107 ⚠️ (미검증) — AMOS C2 IP (Ransom-ISAC 검색 스니펫)
- 37.220.87[.]16 ⚠️ (미검증) — AMOS C2 IP (Ransom-ISAC 검색 스니펫)
- 45.94.47[.]144 ⚠️ (미검증) — AMOS C2 IP (Ransom-ISAC 검색 스니펫)
- 45.94.47[.]145 ⚠️ (미검증) — AMOS C2 IP (Ransom-ISAC 검색 스니펫)
- 45.94.47[.]146 ⚠️ (미검증) — AMOS C2 IP (Ransom-ISAC 검색 스니펫)
- 45.94.47[.]147 ⚠️ (미검증) — AMOS C2 IP (Ransom-ISAC 검색 스니펫)
- 45.94.47[.]149 ⚠️ (미검증) — AMOS C2 IP, Darktrace 보고 (Darktrace 검색 스니펫)
- 45.94.47[.]158 ⚠️ (미검증) — AMOS C2 IP (Ransom-ISAC 검색 스니펫)
- 45.94.47[.]211 ⚠️ (미검증) — AMOS C2 IP, Darktrace 보고 (Darktrace 검색 스니펫)
- 45.131.215[.]56 ⚠️ (미검증) — AMOS C2 IP (Ransom-ISAC 검색 스니펫)
- 45.137.65[.]112 ⚠️ (미검증) — AMOS C2 IP (Ransom-ISAC 검색 스니펫)
- 45.150.33[.]128 ⚠️ (미검증) — AMOS C2 IP (Ransom-ISAC 검색 스니펫)
- 46.101.104[.]172 ⚠️ (미검증) — AMOS C2 IP (Ransom-ISAC 검색 스니펫)
- 62.60.156[.]226 ⚠️ (미검증) — AMOS C2 IP (Ransom-ISAC 검색 스니펫)
- 62.60.216[.]43 ⚠️ (미검증) — AMOS C2 IP (Ransom-ISAC 검색 스니펫)
- 85.209.11[.]155 ⚠️ (미검증) — AMOS EtherHiding C2; Polygon 스마트 계약 통해 C2 주소 동적 조회, Launcher_v1.94.dmg 샘플 연관 (Mallory 2026-12-06 검색 스니펫)
- 85.217.222[.]185 ⚠️ (미검증) — AMOS C2 IP (Ransom-ISAC 검색 스니펫)
- 91.92.242[.]30 ⚠️ (미검증) — AMOS AI 에이전트 캠페인 주요 C2 (Cyera 2026-11-03 검색 스니펫)
- 94.142.138[.]177 ⚠️ (미검증) — AMOS C2 IP (Ransom-ISAC 검색 스니펫)
- 95.163.153[.]80 ⚠️ (미검증) — AMOS C2 IP (Ransom-ISAC 검색 스니펫)
- 95.164.53[.]3 ⚠️ (미검증) — AMOS C2 IP (Ransom-ISAC 검색 스니펫)
- 152.42.143[.]45 ⚠️ (미검증) — AMOS C2 IP (Ransom-ISAC 검색 스니펫)
- 161.35.146[.]120 ⚠️ (미검증) — AMOS C2 IP, Unit42 2026-08-05 감염 관측 (검색 스니펫)
- 178.62.250[.]99 ⚠️ (미검증) — AMOS C2 IP, PCAP 분석에서 하드코딩된 서버 (PCAP 분석 검색 스니펫)
- 185.112.156[.]87 ⚠️ (미검증) — AMOS C2 IP (Ransom-ISAC 검색 스니펫)
- 188.166.78[.]138 ⚠️ (미검증) — AMOS C2 IP, 여러 보고서에서 인용, 2026-07-31 감염 관측 (SOC Prime 검색 스니펫)
- 193.233.132[.]188 ⚠️ (미검증) — AMOS C2 IP (Ransom-ISAC 검색 스니펫)
- 196.251.107[.]171 ⚠️ (미검증) — AMOS C2 IP (Ransom-ISAC 검색 스니펫)

## 파일 해시 (5 검증 SHA-256 + 4 미검증 SHA-256 + 2 미검증 MD5)
### SHA-256 (검증됨)
- `9d2da07aa6e7db3fbc36b36f0cfd74f78d5815f5ba55d0f0405cdd668bd13767` — AMOS 페이로드 (Microsoft 2026-05-06)
- `7ca42f1f23dbdc9427c9f135815bb74708a7494ea78df1fbc0fc348ba2a161ae` — AMOS 페이로드 (Microsoft 2026-05-06)
- `241a50befcf5c1aa6dab79664e2ba9cb373cc351cb9de9c3699fd2ecb2afab05` — AMOS 페이로드 (Microsoft 2026-05-06)
- `522fdfaff44797b9180f36c654f77baf5cdeaab861bbf372ccfc1a5bd920d62e` — AMOS 페이로드 (Microsoft 2026-05-06)
- `42d51feea16eac568989ab73906bbfdd41641ee3752596393a875f85ecf06417` — AMOS 바이너리, Trojan:AtomicSteal.F (Microsoft 2026-02-02)
### SHA-256 (미검증) ⚠️
- `75e2543fa49ab2efbe78edcf36b0d8c9273c4f97f83147d52c342c7725409ffb` ⚠️ (미검증) — AMOS ClickFix Bash 스테이저, arm64/x86_64 공용 (ransom-isac.org 검색 스니펫 — 페치 차단)
- `5390d111dac10f013473e65174481a0054fd58e4d85ec51db4b9716380ad8832` ⚠️ (미검증) — AMOS 바이너리 arm64 빌드, ClickFix 캠페인 (ransom-isac.org 검색 스니펫 — 페치 차단)
- `dc5a26792bac723d4a5c9b14e0f17129328aed1d42b2cfa609ea0f9e005b6ee1` ⚠️ (미검증) — AMOS 바이너리 Intel x86_64 빌드, ClickFix 캠페인 (ransom-isac.org 검색 스니펫 — 페치 차단)
- `ce6dc065752cb46437ce6a200e29d5dbd96473daa72dcce07aa493b821a99ba9` ⚠️ (미검증) — AMOS Mach-O 범용 바이너리, XOR 난독화 (Malwarebox 검색 스니펫)
### MD5 (미검증) ⚠️
- `eaedee8fc9fe336bcde021bf243e332a` ⚠️ (미검증) — AMOS 변종, Spectrum-themed ClickFix 캠페인 (CloudSEK 검색 스니펫)
- `6fd092d86235d7ae35c557523f493674` ⚠️ (미검증) — AMOS 변종, Spectrum-themed ClickFix 캠페인 (CloudSEK 검색 스니펫)

## 지속성 아티팩트 (호스트 IOC)
- `~/.mainhelper` — LaunchAgent 지속성 경로 (ClickFix/AMOS 캠페인, Microsoft 2026-08-05)
- `~/.agent` — AMOS 에이전트 숨김 파일 (Microsoft 2026-05-06)
- `~/Library/Application Support/Google/GoogleUpdate.app/Contents/MacOS/GoogleUpdate` — GoogleUpdate 위장 Mach-O 바이너리 드롭 경로 (Microsoft 2026-05-06)
- `~/LaunchAgents/com.google.keystone.agent.plist` — GoogleUpdate 위장 LaunchAgent plist (Microsoft 2026-05-06)
- `~/Library/LaunchAgents/com.[랜덤값].plist` — AMOS 지속성 LaunchAgent plist (Microsoft 2026-05-06)
- `/Library/LaunchDaemons/com.finder.helper.plist` — AMOS 헬퍼 캠페인 LaunchDaemon (Microsoft 2026-05-06)
- `/tmp/helper` — AMOS 헬퍼 캠페인 임시 드롭 경로 (Microsoft 2026-05-06)
- `/tmp/update` — AMOS 업데이트 캠페인 임시 실행 파일 (Microsoft 2026-05-06)
- `/tmp/starter` — AMOS 스타터 스크립트 임시 경로 (Microsoft 2026-05-06)
- `/tmp/shub_[랜덤ID]` — AMOS 스테이징 디렉토리 패턴 (Microsoft 2026-05-06)
- `~/Library/Caches/com.apple.metadata/com.apple.verified` ⚠️ (미검증) — AMOS ClickFix 캠페인 은닉 파일 (ransom-isac.org 검색 스니펫 — 페치 차단)
- `~/Library/Caches/com.apple.trustd/com.apple.periodic` ⚠️ (미검증) — ClickFix AMOS 로더 은닉 지속성 경로 (검색 스니펫 — 페치 차단)
- `/var/db/.d87352f2` ⚠️ (미검증) — AMOS ClickFix 캠페인 마커 파일 (ransom-isac.org 검색 스니펫 — 페치 차단)

## 최근 캠페인 요약

### AMOS ClickFix 가짜 DirBuster 캠페인 (2026-12-10 업데이트) 🔥 [미검증]
PhishEye 보고(원문 2026-06-07, 2026-12-10 업데이트): openssl base64 디코드+zsh 원라이너 활용 ClickFix 기법으로 Atomic Stealer 전달. 스테이징 도메인 filehazelrocket[.]sbs(캠페인 직전 등록, Cloudflare 프록시). 가짜 DirBuster 다운로드 페이지로 위장. (검색 스니펫 — 미검증, phisheye.com 차단)

### AMOS + ClickFix AI 에이전트 크립토 캠페인 (2026-12-08) [관련 주의 — AMOS 비귀속]
Microsoft 2026-12-08 보고: ClickFix 가짜 CAPTCHA로 wln[.]ink C2 경유 악성 Chrome 확장(PDF Viewer) 설치 및 OpenCode AI 에이전트 악용, 크립토 지갑 탈취. 주의: 본 캠페인은 Windows 대상 PowerShell 기반으로 명시적 AMOS 귀속 없음(직접 페치 확인) — AMOS IOC 목록에 미수록. 도메인 wln[.]ink, pt[.]macbookboost[.]pro, pt[.]macosboost[.]pro, c[.]doghodl[.]com 포함(방어적 주의 대상이나 AMOS 확인 아님).

### AMOS EtherHiding 캠페인 (2026-12-06) 🔥 [미검증]
Mallory 2026-12-06 보고: AMOS 페이로드(Launcher_v1.94.dmg)가 Polygon 블록체인 스마트 계약에서 C2 주소(85.209.11[.]155)를 동적으로 조회하는 EtherHiding 기법 사용. 초기 샘플에 고정 도메인 없어 도메인 차단 우회. (검색 스니펫 — 미검증)

### AMOS AI 에이전트 스킬 캠페인 (2026-09~ 진행 중) [미검증 일부]
악성 AI 에이전트 마켓플레이스(OpenClaw/ClawHub) 스킬 패키지를 통해 AMOS 배포 지속. socifiapp[.]com(탈취 데이터 수신), custom-registry[.]com 및 vorderingenonline[.]com 신규 식별. Cyera(2026-11-03)가 주요 C2 IP 91.92.242[.]30 보고. 개발자·AI 사용자 자격증명 탈취 목적.

### AMOS ClickFix 은폐 캠페인 (2026-07-28~2026-08) [검증]
Microsoft 2026-08-05 보고서. 서버측 브라우저 지문 인식(WebGL GPU 탐지)으로 자동화 분석 도구에는 미끼를 제공하고 실제 macOS 타겟에만 페이로드 전달. 1,650개 이상의 침해된 WordPress 사이트와 154개 순환 C2 호스트명 활용. AMOS 및 MacSync 배포. 오픈 lure에서 cloaked gate 방식으로 진화.

### 로더/스크립트/헬퍼 3중 캠페인 (2026-01~2026-05) [검증]
Microsoft 2026-05-06 분석. 세 가지 별도 캠페인 동시 운영: ①로더(64개 도메인, Base64 Mach-O 드롭), ②스크립트(0x666[.]info 등 C2, 쉘 스크립트 직접 실행), ③헬퍼(24개 도메인, AMOS 헬퍼 바이너리). 4개 SHA-256 해시 확인. Squarespace·Medium·Craft.me 등 정상 플랫폼 서브도메인 악용.

### AMOS/alli-ai 캠페인 (2026-02) [검증]
Microsoft 2026-02-02 분석. 가짜 AI 도구 설치 프로그램으로 위장한 AMOS 배포. alli-ai[.]pro 및 alliai[.]com 도메인, C2 IP 217.119.139[.]117, Trojan:AtomicSteal.F 탐지.

## 이번 실행 변경사항
- 신규: velvet-otter-glagceis[.]life ⚠️ (미검증 도메인 1건)
- 제거: 없음
- 승격(미검증→검증): 없음

## 차단 운영 포맷 (복붙용)

### Domain blocklist (un-defanged, one per line)
```
0x666.info
aforvm.com
ai.foqguzz.com
alli-ai.pro
apple-mac-fix-hidden.medium.com
apexharvestor.digital
applefilevault.com
apricotfilepoint.com
arkypc.com
avafex.com
avipstudios.com
bananafastfile.com
bankafolder.com
beltoxer.com
benefasts-fhgs2.com
beransraol.com
bigbossbro777.com
bintail.com
biopranica.com
boosterjuices.com
boso6ka.com
bulletproofdomai2n.com
cauterizespray.icu
claudecodedoc.squarespace.com
cleanmymacos.org
cloudfilebridge.com
cloudsendhub.com
coco-fun2.com
coco2-hram.com
contatoplus.com
datasphere.us.com
day.foqguzz.com
degassing-mould.digital
dialerformac.com
do2wers.com
domenpozh.net
doqeers.com
dryvecar.com
ejecen.com
enslaveculprit.digital
famiode.com
fastfilenext.com
filecedarwallet.online
filecopperbasket.sbs
filecrimsonsignal.online
filefastdata.com
filemarblegarden.sbs
fileoceanhammer.sbs
filerubyfolder.sbs
filevelvettractor.sbs
ftduk.com
futampako.com
hacelu.com
haploadpin.com
hello-brothers777.com
hilofet.com
hitkrul.com
honestly.ink
isgilan.com
jihiz.com
joeyapple.com
joytion.com
jpbassin.com
kayeart.com
kcbps.com
kofeynayagush.com
korovkamu.com
laislivon.com
lakhov.com
lbarticle.com
lemonfilewave.com
limefilescope.com
mac-storage-guide.squarespace.com
macclean.craft.me
macos-disk-space.medium.com
malext.com
malkim.com
mangocloudfile.com
medoviypirog.com
mentaorb.com
metlafounder.com
metramon.com
metrikcs.com
miappl.com
mikulatur.com
milbiorb.com
molokotarelka.com
mpasvw.com
nibelined.com
nitlebuf.com
octopixeldate.com
octopox.com
orangesmartfile.com
ouilov.com
paralegalmustang.icu
peloetwq71.com
pelorso90la.com
pepepupuchek13.com
perewoisbb0.com
persaniusdimonica8.com
pewqpeee888.com
pewweepor092.com
pilautfile.com
pipipoopochek6.com
pissispissman.com
pla7ina.cfd
play67.cc
poeooeowwo777.com
ptrei.com
quantumdataserver5.homes
rapidfilevault4.cyou
rapidfilevault4.sbs
rapidfilevault5.sbs
rawmrk.com
raxelpak.com
raytherrien.com
reachnv.com
rebidy.com
reews09weersus.com
repqoow77wiqi.com
res2erch-sl0ut.com
res2erch-sl2ut.com
resilientlimb.icu
rhymbil.com
round5on.digital
rvdownloads.com
saramoftah.com
seagalnssteavens.com
stclegion.com
stinarosen.com
swift-sh.com
syncdatavault.com
terafolt.com
thickentributary.digital
tmcnex.com
trehlub.com
uk176video.live
us41web.live
vagturk.com
vcopp.com
we2luck.com
wewannaliveinpice.com
wewannaliveinpicede.com
woupp.com
wriconsult.com
wusetail.com
xeebii.com
yablochnisok.com
```

### IP blocklist (un-defanged, one per line)
```
138.124.93.32
168.100.9.122
199.217.98.33
217.119.139.117
38.244.158.103
38.244.158.56
45.94.47.204
92.246.136.14
95.85.251.177
```

## 출처
- [Atomic macOS AMOS stealer activity — Unit42](https://unit42.paloaltonetworks.com/atomic-macos-amos-stealer-activity/) — 2026-08 — blocked
- [Atomic MacOS (AMOS) stealer infection — SANS ISC](https://isc.sans.edu/diary.html?date=2026-08-02) — 2026-08-02 — blocked
- [Why AMOS matters — Sophos](https://www.sophos.com/en-us/blog/why-amos-matters-the-macos-malware-stealing-data-at-scale) — 2026 — blocked
- [ClickFix campaign targets crypto users with AI coding agent](https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/) — 2026-12-08 — fetched (AMOS 비해당 — Windows/PowerShell/OpenCode AI 에이전트 캠페인, 직접 확인)
- [From open lures to cloaked gates: How a macOS ClickFix campaign learned to hide](https://www.microsoft.com/en-us/security/blog/2026/08/05/macos-clickfix-campaign-learned-hide/) — 2026-08-05 — fetched
- [ClickFix campaign uses fake macOS utilities lures to deliver infostealers](https://www.microsoft.com/en-us/security/blog/2026/05/06/clickfix-campaign-uses-fake-macos-utilities-lures-deliver-infostealers/) — 2026-05-06 — fetched (prior run)
- [MacOS ClickFix AMOS Campaign — RANSOM-ISAC](https://ransom-isac.org/blog/macos-clickfix-amos-campaign/) — 2026-07+ — blocked (ransom-isac.org ENOTFOUND)
- [AMOS Stealer v3 Three-Tier C2 Infrastructure — Breakglass Intelligence](https://intel.breakglass.tech/post/amos-stealer-v3-fully-decrypted-triple-s-box-encryption-wallet-replacement-attacks-and-a-three-tier-c2-infrastructure) — 2026-03 — blocked (intel.breakglass.tech ENOTFOUND)
- [ClickFix Drops Atomic Stealer via Fake DirBuster — PhishEye](https://phisheye.com/blog/clickfix-atomic-stealer-fake-dirbuster-macos) — 2026-12-10 — blocked (phisheye.com ENOTFOUND)
- [AMOS (Atomic macOS Stealer) — Mallory.ai](https://mallory.ai/malware/019ae094-57d9-733f-aecc-63441fd43f70) — 2026-12-06 — search snippet only (미검증)
