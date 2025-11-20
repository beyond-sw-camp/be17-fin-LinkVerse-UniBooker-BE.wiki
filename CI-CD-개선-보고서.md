<html><head></head><body><p>아래는 <strong>전체 내용을 마크다운(Markdown)</strong> 형식으로 깔끔하게 정리한 버전이다.<br>
문서 그대로 복붙하면 바로 GitHub·Notion·보고서에 사용 가능함.</p>
<hr>
<h1>🔧 <strong>CI/CD 개선 보고서 (모놀리식 → MSA 전환 기반)</strong></h1>
<hr>
<h2>## <strong>1. 배경</strong></h2>
<p>기존 시스템은 <strong>모놀리식 구조</strong>로 구성되어 있어 전체 코드가 하나의 빌드·배포 흐름으로 묶여 있었다.<br>
MSA 전환 이후 서비스가 다수로 분리되면서, 각 서비스가 <strong>독립적으로 빌드·배포</strong>될 수 있는 CI/CD 구조가 필요해졌다.</p>
<p>본 문서에서는 기존 Jenkins 기반 파이프라인을 개선하고, Argo CD 및 Argo Rollouts를 도입하여 배포 구조를 GitOps 방식으로 전환한 내용을 정리한다.</p>
<hr>
<h2>## <strong>2. 기존 파이프라인 구조 및 문제점</strong></h2>
<h3>### 🔹 기존 구조</h3>
<ul>
<li>
<p>Jenkins 단일 파이프라인</p>
</li>
<li>
<p>Blue/Green 배포를 Jenkins 스크립트로 직접 실행</p>
</li>
<li>
<p>캐시 미사용 (Gradle / Kaniko)</p>
</li>
<li>
<p>GitOps 미적용 → 모든 배포 명령이 Jenkins에서 직접 실행됨</p>
</li>
</ul>
<h3>### 🔹 문제점 요약</h3>

문제점 | 설명
-- | --
모놀리식 기반 빌드 | 특정 모듈만 빌드 불가, 전체 프로젝트 빌드 발생
캐시 미사용 | Gradle 의존성·Kaniko 레이어 매 빌드마다 재생성
Jenkins 직접 배포 | 배포 실패/롤백 로직 유지보수 난이도 증가
Blue-Green 구현 부담 | Shell 스크립트로 직접 구현하여 안정성 낮음


<hr>
<h2>## <strong>5. 종합 개선 효과</strong></h2>
<h3>### 🔹 MSA 구조 최적화</h3>
<ul>
<li>
<p>각 서비스가 <strong>독립적으로 빌드/배포</strong></p>
</li>
<li>
<p>모듈별 Jenkinsfile 및 Gradle task 지정 가능</p>
</li>
</ul>
<h3>### 🔹 빌드 성능 및 효율성 향상</h3>
<ul>
<li>
<p>Gradle/Kaniko 캐시 도입으로 빌드 시간 50~70% 단축</p>
</li>
<li>
<p>네트워크 및 스토리지 비용 감소</p>
</li>
</ul>
<h3>### 🔹 배포 안정성·자동화 강화</h3>
<ul>
<li>
<p>Argo CD 자동 동기화 &amp; 배포</p>
</li>
<li>
<p>Rollouts 기반 배포 멱등성 확보</p>
</li>
<li>
<p>Git 저장소에서 모든 배포 이력 관리</p>
</li>
</ul>
<hr>
<h2>## <strong>6. 결론</strong></h2>
<p>모놀리식 구조에서 MSA로 전환함에 따라 기존 Jenkins 중심 파이프라인은 확장성과 유지보수 한계가 발생했다.<br>
이를 해결하기 위해 캐시 기반 빌드 최적화와 GitOps 기반 배포 체계를 도입하여, <strong>성능·안정성·확장성 모두 개선된 CI/CD 시스템을 구축하였다.</strong></p>
<hr>