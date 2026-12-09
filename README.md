# 안녕하세요, 이남형입니다 👋

**Kubernetes 기반 그룹웨어 솔루션 기술지원 엔지니어**
고객사 서버 장애의 원인을 끝까지 추적해 해결하는 일을 하고 있습니다.

---

## 🙋 저는 이런 사람입니다

**"왜 그런지"가 납득될 때까지 파고듭니다.**
재기동으로만 버티던 장애도 로그와 데이터를 연결해 근본 원인을 찾아야 마음이 놓입니다. 그러면서도 제 판단을 고집하지 않습니다. 반복 장애를 분석하면서, 제가 세운 결론을 반대 데이터가 나올 때마다 두 번 스스로 고쳤습니다.

**실행보다 검증을 먼저 합니다.**
약 2,000곳에 적용할 배포 스크립트를 바로 돌리지 않고 테스트베드에서 먼저 검증해 문제 6건을 미리 막았습니다. 운영 서버에서는 조회부터 하고, 영향이 확인된 작업만 진행합니다.

**혼자 아는 데서 끝내지 않습니다.**
장애 대응 과정과 원인을 문서로 정리하고, 반복되던 확인 작업은 진단 스크립트로 만들어 팀에 공유했습니다.

---

## 🛠 주요 업무 사례

> 📂 상세 분석 문서: **[troubleshooting 저장소](https://github.com/beenlee1999/troubleshooting)**

| 사례 | 내용 | 키워드 |
|---|---|---|
| **배포 스크립트 검증·고도화** | Git 계정 변경으로 멈춘 고객사 자동 업데이트. 약 2,000곳 일괄 적용 전 테스트베드에서 검증해 문제 6건의 원인을 찾아 반영 | Kubernetes · ArgoCD · Helm · GitLab · Bash |
| **파일시스템 손상 클러스터 복구** | CRI-O·etcd WAL·Kafka가 동시에 손상된 클러스터. 손상 범위를 특정하고, etcd 복사본 시험 복원으로 재설치 없는 복구 근거를 제시 | CentOS 7 · XFS · CRI-O · etcd |
| **JVM Full GC 반복 장애 분석** | 6차례 반복된 사내 JIRA 응답 불능. GC 지표·스레드 덤프·로그를 연결해, 보드 요청 1건이 Old 영역의 약 80%를 점유함을 재현으로 확인 | JVM(G1GC) · jstat · jstack |
| **보안장비 세션 차단 분석** | 이미지 다운로드가 매번 24KB에서 멈추는 문제. tcpdump로 보안장비의 내용 기반 세션 차단을 밝히고 HTTPS 경로로 우회 | TCP · tcpdump · IPS |
| **방화벽 NAT·인증서 경로 추적** | "인증서가 갱신 안 됐다"는 문의. 서버는 정상이었고, 443 NAT가 서버 관리 콘솔(iLO)로 잘못 연결된 것이 원인 | TLS/SNI · NAT · DNS · traefik |
| **회선 포화 지연 분석** | 서버는 한가한데 메뉴가 무한로딩. nginx 프록시 구간별 지연을 비교해 설치파일 동시 다운로드 360건으로 인한 회선 포화를 찾아냄 | nginx · 로그 분석 · 대역폭 |
| **장애 1차 진단 도구** | 장애 초기에 반복하던 확인 작업을 모아, Kubernetes/Docker 환경을 자동 감지하는 읽기 전용 진단 스크립트를 만들어 팀에 공유 | Bash · Kubernetes · Docker · Linux |

---

## 💻 기술

<p align="left">
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=Kubernetes&logoColor=white"/>&nbsp;
<img src="https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white"/>&nbsp;
<img src="https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=Helm&logoColor=white"/>&nbsp;
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=Docker&logoColor=white"/>&nbsp;
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=Linux&logoColor=black"/>&nbsp;
<img src="https://img.shields.io/badge/AWS-333664?style=flat-square&logo=amazon-aws&logoColor=white"/>&nbsp;
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=Python&logoColor=white"/>&nbsp;
<img src="https://img.shields.io/badge/GitLab-FC6D26?style=flat-square&logo=GitLab&logoColor=white"/>&nbsp;
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/>
</p>

- **Container / Orchestration**: Kubernetes, CRI-O, Docker, Helm, ArgoCD, etcd
- **OS / Infra**: Linux(CentOS), XFS, Bash
- **Network**: TCP/IP, tcpdump, TLS/SNI, DNS, NAT, nginx, traefik
- **Troubleshooting**: JVM(G1GC) 분석, jstat, jstack, 로그 역추적
- **Tools**: GitLab, JIRA, Claude Code

---

## 🎯 목표

현장 장애 대응 경험을 바탕으로 **인프라·클라우드 엔지니어**로 성장하고 싶습니다.
