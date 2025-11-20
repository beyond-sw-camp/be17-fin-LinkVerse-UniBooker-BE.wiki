
<h1><strong>CI/CD 개선 보고서 (모놀리식 → MSA 전환 기반)</strong></h1>
<hr>
<h2><strong>1. 배경</strong></h2>
<p>기존 시스템은 <strong>모놀리식 구조</strong>로 구성되어 있어 전체 코드가 하나의 빌드·배포 흐름으로 묶여 있었다.<br>
MSA 전환 이후 서비스가 다수로 분리되면서, 각 서비스가 독립적으로 빌드·배포될 수 있는 CI/CD 구조가 필요해졌다.</p>
<p>본 문서에서는 기존 Jenkins 기반 파이프라인을 개선하고, Argo CD 및 Argo Rollouts를 도입하여 배포 구조를 GitOps 방식으로 전환한 내용을 정리한다.</p>
<hr>
<h2><strong>2. 기존 파이프라인 구조 및 문제점</strong></h2>
<p align="center">
  <img src="https://github.com/user-attachments/assets/740540e3-db09-489b-adfe-4c71f55ff890" width="400px">
</p>

<h3>🔹 기존 구조</h3>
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
<h3>🔹 문제점 요약</h3>

문제점 | 설명
-- | --
모놀리식 기반 빌드 | 특정 모듈만 빌드 불가 → 전체 프로젝트 빌드
캐시 미사용 | Gradle 의존성·Kaniko 레이어 매 번 재생성
Jenkins 직접 배포 | 배포 실패/롤백 로직 유지보수 어려움
Blue-Green 부담 | Shell로 직접 구현해야 함

<h2>3. 개선 목표</h2>
MSA 구조에 맞춘 서비스 단위 빌드·배포 체계 확립

Gradle 및 Kaniko 캐시 활용으로 빌드 속도 최적화

GitOps 기반 선언적 배포 자동화 구축

배포 안정성을 위한 Argo Rollouts 적용

<h2>4. 개선 내용</h2>

<p align="center">
  <img src="https://github.com/user-attachments/assets/c7616e42-1bb7-45a5-abae-280fe8e8a70c" width="400px">
</p>

<h3 data-start="1003" data-end="1044">✅ 개선 1. <strong data-start="1019" data-end="1044">Gradle &amp; Kaniko 캐시 도입</strong></h3>
<h4 data-start="1046" data-end="1059"><strong data-start="1051" data-end="1059">개선 전</strong></h4>
<ul data-start="1060" data-end="1167">
<li data-start="1060" data-end="1098">
<p data-start="1062" data-end="1098">Jenkins PodTemplate에 <code data-start="1083" data-end="1093">emptyDir</code> 사용</p>
</li>
<li data-start="1099" data-end="1135">
<p data-start="1101" data-end="1135">파드가 종료되면 Gradle, Kaniko 캐시 모두 삭제</p>
</li>
<li data-start="1136" data-end="1167">
<p data-start="1138" data-end="1167">매 빌드 시 전체 다운로드 및 전체 레이어 빌드 실행</p>
</li>
</ul>
<h4 data-start="1169" data-end="1182"><strong data-start="1174" data-end="1182">개선 후</strong></h4>
<pre class="overflow-visible!" data-start="1183" data-end="1456"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yaml"><span><span><span class="hljs-attr">volumes:</span></span><span>
  </span><span><span class="hljs-bullet">-</span></span><span> </span><span><span class="hljs-attr">name:</span></span><span> </span><span><span class="hljs-string">gradle-cache</span></span><span>
    </span><span><span class="hljs-attr">persistentVolumeClaim:</span></span><span>
      </span><span><span class="hljs-attr">claimName:</span></span><span> </span><span><span class="hljs-string">gradle-cache-pvc</span></span><span>
  </span><span><span class="hljs-bullet">-</span></span><span> </span><span><span class="hljs-attr">name:</span></span><span> </span><span><span class="hljs-string">kaniko-cache</span></span><span>
    </span><span><span class="hljs-attr">persistentVolumeClaim:</span></span><span>
      </span><span><span class="hljs-attr">claimName:</span></span><span> </span><span><span class="hljs-string">kaniko-cache-pvc</span></span><span>
  </span><span><span class="hljs-bullet">-</span></span><span> </span><span><span class="hljs-attr">name:</span></span><span> </span><span><span class="hljs-string">workspace-volume</span></span><span>
    </span><span><span class="hljs-attr">persistentVolumeClaim:</span></span><span>
      </span><span><span class="hljs-attr">claimName:</span></span><span> </span><span><span class="hljs-string">workspace-pvc</span></span><span>
</span></span></code></div></div></pre>
<h4 data-start="1458" data-end="1469"><strong data-start="1463" data-end="1469">효과</strong></h4>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">

항목 | 개선 전 | 개선 후
-- | -- | --
Gradle 빌드 | 의존성 매번 재다운로드 | 캐시 재사용 (60~80% 감소)
Kaniko 이미지 빌드 | 모든 레이어 재빌드 | 캐시 기반 레이어 재사용
전체 빌드 시간 | 4~6분 | 1.5~3분

</div></div>

<h3 data-start="1652" data-end="1710"> ✅ 개선 2. <strong data-start="1668" data-end="1710">Argo CD + Argo Rollouts 도입 (GitOps 전환)</strong></h3>
<h4 data-start="1712" data-end="1725"><strong data-start="1717" data-end="1725">개선 전</strong></h4>
<ul data-start="1726" data-end="1829">
<li data-start="1726" data-end="1756">
<p data-start="1728" data-end="1756">Jenkins가 Kubernetes에 직접 배포</p>
</li>
<li data-start="1757" data-end="1785">
<p data-start="1759" data-end="1785">Blue/Green 로직을 Shell로 구현</p>
</li>
<li data-start="1786" data-end="1808">
<p data-start="1788" data-end="1808">배포 이력 Git에 저장되지 않음</p>
</li>
<li data-start="1809" data-end="1829">
<p data-start="1811" data-end="1829">Jenkins 장애 시 배포 불가</p>
</li>
</ul>
<h4 data-start="1831" data-end="1844"><strong data-start="1836" data-end="1844">개선 후</strong></h4>
<ul data-start="1845" data-end="1973">
<li data-start="1845" data-end="1888">
<p data-start="1847" data-end="1888">Jenkins → <strong data-start="1857" data-end="1888">이미지 빌드 + Git 리포지토리 업데이트만 수행</strong></p>
</li>
<li data-start="1889" data-end="1929">
<p data-start="1891" data-end="1929">Argo CD → Git 변경 자동 감지 후 Kubernetes 배포</p>
</li>
<li data-start="1930" data-end="1973">
<p data-start="1932" data-end="1973">Argo Rollouts → Blue/Green 및 Canary 자동 제어</p>
</li>
</ul>
<h4 data-start="1975" data-end="1986"><strong data-start="1980" data-end="1986">효과</strong></h4>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">

항목 | 개선 전 | 개선 후
-- | -- | --
배포 방식 | Jenkins 직접 배포 | GitOps 자동 배포
배포 전략 | Shell 기반 Blue/Green | Rollouts 기반 Blue/Green & Canary
롤백 | 수동 처리 | 자동 롤백 기능 제공
관리성 | 스크립트 유지보수 필요 | 선언적 YAML 관리

</div></div>
<p align="center">
  <img src="https://github.com/user-attachments/assets/8663c0df-e39d-4f48-84e3-2c0f87768017" width="800px">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/beaef7c4-1fbc-4840-9f73-05dda3ede639" width="800px">
</p>

<h2><strong>5. 종합 개선 효과</strong></h2>
<h3>🔹 MSA 구조에 최적화</h3>
<ul>
<li>
<p>서비스 단위로 빌드/배포 가능</p>
</li>
<li>
<p>모듈별 Jenkinsfile/Gradle task 적용 가능</p>
</li>
</ul>
<h3>🔹 빌드 성능 향상</h3>
<ul>
<li>

<p>Gradle·Kaniko 캐싱</p>
</li>
<li>
<p>빌드 시간 50~70% 단축</p>
</li>
</ul>
<h3>🔹 배포 안정성 강화</h3>
<ul>
<li>
<p>Argo CD 자동 동기화</p>
</li>
<li>
<p>Rollouts 기반 안정적인 배포</p>
</li>
<li>
<p>Git에서 모든 배포 이력 관리</p>
</li>
</ul>
<hr>
<h2><strong>6. 결론</strong></h2>
<p>모놀리식 구조에서 MSA로 전환하면서 기존 Jenkins 중심 파이프라인만으로는 확장 한계가 존재했다.<br>
Gradle/Kaniko 캐시 기반 성능 최적화와 GitOps 기반 배포 구조를 도입함으로써<br>
<strong>성능, 안정성, 확장성 모두 개선된 CI/CD 체계를 구축할 수 있었다.</strong></p>
<hr>

[CICD 매니페스트 파일, 젠킨스 파일 보러가기](https://github.com/beyond-sw-camp/be17-fin-LinkVerse-UniBooker-BE/tree/feature/%23210_msa_integration_main/cicd)
