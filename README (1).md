# 🏦 금융권 네트워크 · 가상화 인프라 구축 프로젝트 (Bank Network & Virtualization)

> **핀코어뱅크(Bankup)**의 보안성·가용성·감사 추적성을 확보하기 위해 **주센터(서울)–DR센터(대전) 이중화 네트워크**와 **업무/관리 분리형 VMware vSphere 가상화 인프라**를 설계 및 구축한 프로젝트입니다.

---

## 📌 1. 프로젝트 개요 및 물리 센터 구성

![센터 물리 구성도](./images/center-overview.png)

* **주센터 (서울)**
  * **3F 주센터 전산실:** 코어 네트워크, 방화벽, 가상화 서버 클러스터
  * **2F 관제실 (NOC):** 장애 감시, 로그 관제
  * **1F 운영·업무공간:** 업무 단말, 관리자 접속
* **DR센터 (대전)**
  * **2F DR 전산실:** 복제 DB, DR 방화벽 및 코어 장비
  * **1F 관제·운영실:** 상태 감시, 재해복구 전환 및 원복

---

## 🎯 2. 고객 요구사항 및 인프라 개선 (AS-WAS → AS-IS)

![기존 인프라 문제 및 개선](./images/requirements.png)

| 고객 요구사항 | 기존 문제 (AS-WAS) | 개선 결과 (AS-IS) | 적용 기술 |
| :--- | :--- | :--- | :--- |
| **안전한 업무 환경**<br>(업무망 간 비인가 접근 차단) | **망 경계 혼재**<br>업무망과 관리망 경계 불명확으로 비인가 접근 위험 | **망 분리 및 보안 강화** | `VRF`, `VDS`, `VLAN` |
| **투명한 관리 체계**<br>(관리자 접근 통제 및 이력 추적) | **권한 및 감사 이력 미흡**<br>관리자 권한 통제 및 접근·변경 이력 추적 불가 | **중앙 인증 및 감사 강화** | `AAA`, `Jump Server`, `Syslog` |
| **안정적인 금융 서비스**<br>(서비스 연속성 및 재해 복구) | **서비스 연속성 취약**<br>DR 전환 리허설 부족 및 단일 경로로 자동 우회 불가 | **서비스 연속성 확보** | `DR 전환 리허설`, `OSPF`, `VRRP`, `HA` |

---

## 🌐 3. 네트워크 아키텍처

![네트워크 아키텍처](./images/network-architecture.png)

### 구역별(Zone) 설계
* **인터넷 · 통신사 ZONE:** `ISP-A`, `ISP-B` 듀얼 회선 이중화 및 `AWS Cloud` 연동
* **지점 ZONE (BR1):** `BR1-R1/R2`, `BR1-SW1/SW2` 이중화 구성 (창구, 키오스크, 직원 PC, 관리 단말 수용)
* **주센터 인터넷 경계 & 보안 ZONE:**
  * 경계 라우터(`EDGE-R1/R2`, `R1~R4`) 및 방화벽(`FW-1 Active` / `FW-2 Standby`) 이중화
  * 외부 공개 서비스를 위한 `DMZ ZONE` (`WEB-1`, `WEB-2`) 분리
* **업무 코어 ZONE:** `CORE1`, `CORE2` L3 스위치 이중화 및 구역별 VRF 논리적 망 분리
  * `MGMT VRF` (VLAN 10) / `PROD VRF` (VLAN 50) / `DEV VRF` (VLAN 52) / `BACKUP VRF` (VLAN 60)
* **관리 ZONE:** `MGMT-SW1/SW2` 하단에 `JUMP`, `AAA`, `SYSLOG`, `NMS`, `NTP` 배치하여 중앙 통제 및 감사 체계 구축
* **DR센터 (재해복구):** 주센터와 **전용회선**으로 연결, `DR-R1/R2`, `DR-FW1/FW2`, `DR-CORE1/CORE2` 및 복제 DB·DR 웹 서버 구성

---

## 🖥️ 4. 가상화 아키텍처 (VMware vSphere)

![가상화 구성도](./images/virtualization-architecture.png)

### 핵심 설계 원칙
1. **물리 NIC 단위 트래픽 분리:** 서비스 망(`vmnic0·1`)과 vMotion·스토리지 망(`vmnic2·3`)을 물리적으로 분리
2. **스토리지 접근 통제:** 운영 저장소(`win-stor01` iSCSI)는 운영 호스트(`esxi-m01`, `esxi-m02`)만 IQN 허용 목록으로 접속하고, 정보계·개발 호스트(`esxi-m03`)는 차단
3. **관리·업무 저장소 완전 격리:** 관리 VM 데이터는 관리 클러스터 전용 `vSAN`에만 저장하여 업무 저장소와 분리
4. **비라우팅 전용망 구성:** `vMotion (VLAN 20)`, `iSCSI (VLAN 30)`, `vSAN (VLAN 31)`은 외부로 라우팅되지 않는 전용망 및 `MTU 9000` 적용

### 클러스터 구성 상세

#### 1) `CL-MAIN` (업무 클러스터)
* **클러스터 기능:** EVC Broadwell, HA, DRS 규칙 (운영 VM은 `esxi-m01`, `esxi-m02`에만 배치)
* **가상 스위치:**
  * `DVS-MAIN` (`vmnic0·1`, U1 Active / U2 Standby): `DPG-MGMT-10`, `DPG-PROD-50`, `DPG-DEV-52`, `DPG-BACKUP-60`
  * `DVS-DIRECT` (`vmnic2·3`, MTU 9000, 비라우팅): `DPG-VMOTION-20`, `DPG-ISCSI-A-30`, `DPG-ISCSI-B-30`
* **호스트 및 주요 VM:**
  * `esxi-m01` (운영·채널계): `tx-db01 (.50.111)`, `tx-app01 (.50.112)`
  * `esxi-m02` (운영·계정계): `tx-app02 (.50.113)`, `ch-web01 (.50.114)`
  * `esxi-m03` (정보계·개발): 정보계·개발 VM (VLAN 52)
* **운영 저장소 (`win-stor01` iSCSI 타깃):**
  * 포털 `10.10.30.10:3260`, LUN 0·1, Round Robin 다중 경로(4개)
  * IQN 허용: `esxi-m01`, `esxi-m02` 허용 / `esxi-m03` 차단

#### 2) `CL-MGMT` (관리 클러스터)
* **호스트:** `esxi-g01`, `esxi-g02`, `esxi-g03` (관리 VM 전용: `vcsa`, `dns01`, `jump01`, `log01` 등)
* **가상 스위치:** `vSwitch0` (표준 스위치, 관리용), `DVS-VSAN` (`vmnic2·3`, MTU 9000, `DPG-VSAN-31`)
* **관리 저장소 (`vsanDatastore`):**
  * `g01~g03` 로컬 디스크(캐시 20GB · 용량 60GB) 기반 vSAN 구성
  * 정책 `MGMT-FTT1` (`FTT=1`, 복사본 2 + 감시 1), 업무 호스트(`m01~m03`)에서는 비가시화

---

## 📂 5. 디렉터리 구조 (예정)

```text
bank-network-virtualization/
├── README.md
├── images/
│   ├── center-overview.png
│   ├── requirements.png
│   ├── network-architecture.png
│   └── virtualization-architecture.png
├── docs/
│   ├── 01-network-design.md
│   ├── 02-virtualization-design.md
│   └── 03-troubleshooting-and-verification.md
└── configs/
```
