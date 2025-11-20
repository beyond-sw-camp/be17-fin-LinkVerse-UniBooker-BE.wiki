<h1>🔧 CI/CD 개선 보고서</h1>
<h3>(모놀리식 → MSA 전환 기반 파이프라인 고도화)</h3>
<hr>
<h2><strong>1. 배경</strong></h2>
<p>기존 시스템은 모놀리식 구조로 구성되어 있어<br>
빌드·배포가 전체 서비스 단위로 묶여 있었고, 단일 Jenkins 파이프라인에서 모든 과정을 처리하고 있었다.</p>
<p>MSA 전환 이후 API 서비스가 분리되면서,<br>
각 서비스별로 <strong>독립적인 빌드·배포 체계</strong>가 필요해졌다.</p>
<hr>
<h2><strong>2. 기존 파이프라인 구조</strong></h2>
<h3>📌 구조 요약</h3>
<ul>
<li>
<p><strong>Jenkins 단일 파이프라인</strong></p>
</li>
<li>
<p>Blue-Green 배포는 Jenkins 내부 스크립트로 직접 제어</p>
</li>
<li>
<p>캐시 미사용으로 빌드 시간 증가</p>
</li>
<li>
<p>GitOps 미적용 → 배포 이력 Git에 남지 않음</p>
</li>
</ul>
<h3>📌 문제점</h3>

문제 | 설명
-- | --
모놀리식 기반 빌드 | 특정 모듈만 빌드 불가, 전체 빌드 발생
캐시 미사용 | Gradle·Kaniko 매번 전체 다운로드·전체 빌드
Jenkins가 배포 직접 담당 | 배포 실패/롤백 로직 유지보수 어려움
배포 표준화 부족 | Blue-Green 로직을 Shell 스크립트로 직접 구현


<hr>
<h2><strong>5. 종합 효과</strong></h2>
<h3>🔹 MSA 구조에 최적화된 CI/CD 확립</h3>
<ul>
<li>
<p>서비스 단위 빌드</p>
</li>
<li>
<p>서비스 단위 배포</p>
</li>
<li>
<p>Git 기반 변경 관리</p>
</li>
</ul>
<h3>🔹 빌드 속도·안정성 향상</h3>
<ul>
<li>
<p>캐시 도입으로 빌드 속도 50~70% 감소</p>
</li>
<li>
<p>Kaniko 캐시로 이미지 재빌드 최소화</p>
</li>
</ul>
<h3>🔹 배포 자동화·안정성 강화</h3>
<ul>
<li>
<p>Argo CD 자동 동기화</p>
</li>
<li>
<p>Rollouts 기반 Blue/Green·Canary</p>
</li>
<li>
<p>배포 이력 Git에 영구적으로 관리</p>
</li>
</ul>
<hr>
<h2><strong>6. 결론</strong></h2>
<p>모놀리식에서 MSA로 전환한 환경에 맞추어<br>
<strong>CI(빌드)–CD(배포)의 역할을 명확히 분리</strong>하고,<br>
캐시·GitOps·Rollouts를 도입하여<br>
빌드 성능, 배포 안정성, 운영 효율을 크게 향상시켰다.</p>