# 🌌 SKYLINE Version Naming System

> **Lowercase-only versioning system designed to prevent visual ambiguity and release mistakes.**  
> 시각적 혼동과 대소문자 착오로 인한 배포 사고를 방지하기 위해  
> **버전 구분 문자를 소문자로만 사용하는 SKYLINE 공식 버전 명명 시스템**

---

## ✨ Highlights

- 🔤 **Lowercase-only standard** (mandatory)
- 🧭 Clear release stage identification
- 🧱 Feature-based build versioning
- 🩹 Safe and traceable hotfix tracking
- 📦 Git / GitHub / CI-friendly format

---

## 📌 Version Format

[release type][number]b[build]h[hotfix]

shell
Copy code

### Examples

t1b3h0 // test build
a2b7h1 // actual release with hotfix
p1b7h2 // emergency patch

yaml
Copy code

---

## 🔤 Release Type

| Code | Name   | Description |
|------|--------|-------------|
| `t`  | test   | Internal testing, QA, verification |
| `a`  | actual | Live production release |
| `p`  | patch  | Emergency fix / hotfix release |

> ⚠️ **Release type characters must always be lowercase**  
> Uppercase usage (T, A, P) is strictly forbidden.

---

## 🧱 Build (`b`)

| Item | Description |
|------|-------------|
| Meaning | Feature-level update |
| Increment when | New features, balance changes, refactoring |
| Initial value | `1` |
| On change | Hotfix (`h`) resets to `0` |

**Example**
t1b2h0

yaml
Copy code

---

## 🩹 Hotfix (`h`)

| Item | Description |
|------|-------------|
| Meaning | Bug fix without feature changes |
| Increment when | Crash fixes, urgent bug fixes |
| Initial value | `0` |
| Limitation | Build (`b`) must not change |

**Example**
a1b2h3

yaml
Copy code

---

## 🔁 Version Increment Rules

| Scenario | Result |
|---------|--------|
| New feature added | `b +1`, `h = 0` |
| Bug fix only | `h +1` |
| Test → Live | `t → a` |
| Emergency fix | `a → p` |
| Hotfix exceeds 5 | Increase `b` recommended |

---

## ✅ Mandatory Rules

1. **Lowercase only (no exceptions)**
2. **Test (`t`) is required before Actual (`a`)**
3. **Patch (`p`) must not increase build**
4. **Version names must never roll back**
5. **Git tags, releases, and documentation must match exactly**

---

## 🏷 Recommended Git Usage

- **Git Tag**
v-a2b4h0

markdown
Copy code

- **Release Title**
SKYLINE a2b4h0

markdown
Copy code

- **Patch Commit Prefix**
[patch] p2b4h1

yaml
Copy code

---

---

# 🇰🇷 SKYLINE 버전 명명 시스템

> **대소문자 혼동으로 인한 불상사를 방지하기 위해  
> 모든 버전 구분 문자를 소문자로 통일한 SKYLINE 공식 버전 시스템**

---

## 📌 버전 형식

[릴리즈 타입][번호]b[빌드]h[핫픽스]

shell
Copy code

### 예시

t1b3h0 // 테스트 버전
a2b7h1 // 정식 배포 + 핫픽스
p1b7h2 // 긴급 패치

yaml
Copy code

---

## 🔤 릴리즈 타입

| 문자 | 의미 | 설명 |
|------|------|------|
| `t` | test | 내부 테스트 / QA / 검증 |
| `a` | actual | 정식 운영 배포 |
| `p` | patch | 긴급 패치 / 핫픽스 |

> ⚠️ **대문자 사용 금지 (필수 규칙)**

---

## 🧱 빌드 (`b`)

| 항목 | 설명 |
|------|------|
| 의미 | 기능 단위 업데이트 |
| 증가 조건 | 기능 추가, 밸런스 변경, 구조 수정 |
| 초기값 | `1` |
| 변경 시 | 핫픽스(`h`)는 `0`으로 초기화 |

---

## 🩹 핫픽스 (`h`)

| 항목 | 설명 |
|------|------|
| 의미 | 기능 변경 없는 버그 수정 |
| 증가 조건 | 크래시, 긴급 오류 수정 |
| 초기값 | `0` |
| 제한 | 빌드 변경 없이 사용 |

---

## 🔁 버전 증가 규칙

| 상황 | 결과 |
|------|------|
| 신규 기능 추가 | `b +1`, `h = 0` |
| 버그 수정 | `h +1` |
| 테스트 → 정식 | `t → a` |
| 긴급 수정 | `a → p` |
| 핫픽스 5회 초과 | `b` 증가 권장 |

---

## ✅ 필수 운영 규칙

1. **모든 버전 문자는 소문자만 사용**
2. **정식 배포(`a`) 전 테스트(`t`) 필수**
3. **패치(`p`)는 빌드 증가 금지**
4. **버전 롤백 금지**
5. **Git / 릴리즈 / 문서 표기 통일**

---

## 📄 License

This versioning system is maintained as an internal standard of the SKYLINE project.
