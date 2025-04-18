# 프로젝트 이름 AI Wiki
### 서비스 바로가기
[AI Repository](https://github.com/100-hours-a-week/11-ellu-ai)
<br />
## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [모델 아키텍처](#모델-아키텍처)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)
<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| MM/DD ~ | 작업 내용 작성 |
<br />


<br />

## 1. API 명세
<h2 data-start="182" data-end="201" class="">1. 엔드포인트 목록 및 기능</h2>
<h3 data-start="203" data-end="226" class=""><code data-start="210" data-end="226">POST /ai/notes</code></h3>
<ul data-start="228" data-end="467">
<li data-start="228" data-end="322" class="">
<p data-start="230" data-end="322" class=""><strong data-start="230" data-end="239">기능 설명</strong><br data-start="239" data-end="242">
사용자가 업로드한 <strong data-start="254" data-end="261">회의록</strong>과 <strong data-start="263" data-end="273">사용자 정보</strong>를 바탕으로 LLM 모델이 회의 내용을 분석하고, 주요 <strong data-start="304" data-end="314">키워드 목록</strong>을 생성합니다.</p>
</li>
<li data-start="324" data-end="467" class="">
<p data-start="326" data-end="335" class=""><strong data-start="326" data-end="335">세부 내용</strong></p>
<ul data-start="338" data-end="467">
<li data-start="338" data-end="376" class="">
<p data-start="340" data-end="376" class=""><strong data-start="340" data-end="348">입력 값</strong>: 회의록 텍스트, 닉네임, 포지션, 프로젝트 ID</p>
</li>
<li data-start="379" data-end="417" class="">
<p data-start="381" data-end="417" class=""><strong data-start="381" data-end="389">출력 값</strong>: 추출된 <code data-start="395" data-end="405">keywords</code>와 <code data-start="407" data-end="417">position</code></p>
</li>
<li data-start="420" data-end="440" class="">
<p data-start="422" data-end="440" class=""><strong data-start="422" data-end="430">성공 시</strong>: <code data-start="432" data-end="440">200 OK</code></p>
</li>
<li data-start="443" data-end="467" class="">
<p data-start="445" data-end="467" class=""><strong data-start="445" data-end="453">오류 시</strong>: <code data-start="455" data-end="460">400</code>, <code data-start="462" data-end="467">500</code></p>
</li>
</ul>
</li>
</ul>
<hr data-start="469" data-end="472" class="">
<h3 data-start="474" data-end="503" class=""><code data-start="481" data-end="503">POST /ai/notes/tasks</code></h3>
<ul data-start="505" data-end="741">
<li data-start="505" data-end="589" class="">
<p data-start="507" data-end="589" class=""><strong data-start="507" data-end="516">기능 설명</strong><br data-start="516" data-end="519">
이전 단계에서 생성된 <strong data-start="533" data-end="540">키워드</strong>와 <strong data-start="542" data-end="549">포지션</strong>을 기반으로, 해당 키워드에 대한 <strong data-start="568" data-end="581">상세 태스크 목록</strong>을 생성합니다.</p>
</li>
<li data-start="591" data-end="741" class="">
<p data-start="593" data-end="602" class=""><strong data-start="593" data-end="602">세부 내용</strong></p>
<ul data-start="605" data-end="741">
<li data-start="605" data-end="639" class="">
<p data-start="607" data-end="639" class=""><strong data-start="607" data-end="615">입력 값</strong>: <code data-start="617" data-end="627">keywords</code>, <code data-start="629" data-end="639">position</code></p>
</li>
<li data-start="642" data-end="691" class="">
<p data-start="644" data-end="691" class=""><strong data-start="644" data-end="652">출력 값</strong>: <code data-start="654" data-end="666">task_title</code>, <code data-start="668" data-end="676">detail</code>로 구성된 상세 태스크 목록</p>
</li>
<li data-start="694" data-end="714" class="">
<p data-start="696" data-end="714" class=""><strong data-start="696" data-end="704">성공 시</strong>: <code data-start="706" data-end="714">200 OK</code></p>
</li>
<li data-start="717" data-end="741" class="">
<p data-start="719" data-end="741" class=""><strong data-start="719" data-end="727">오류 시</strong>: <code data-start="729" data-end="734">400</code>, <code data-start="736" data-end="741">500</code></p>
</li>
</ul>
</li>
</ul>
<hr data-start="743" data-end="746" class="">
<h2 data-start="748" data-end="772" class="">2. API 입력 및 출력 형식 명세서</h2>
<h3 data-start="774" data-end="796" class=""><code data-start="780" data-end="796">POST /ai/notes</code></h3>
<p data-start="798" data-end="814" class=""><strong data-start="798" data-end="814">Request Body</strong></p>
<pre class="overflow-visible!" data-start="815" data-end="920"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">json</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="복사"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>복사</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>편집</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"meeting_note"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"회의록 내용..."</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"nickname"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"닉네임"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"project_id"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">1</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"position"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"BE"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<div class="group pointer-events-none relative flex justify-center *:pointer-events-auto"><span class="pointer-events-none absolute start-full top-4 z-10 hidden h-full w-fit ps-2 md:block" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary pointer-events-auto rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span><div class="tableContainer horzScrollShadows relative">

| 필드명 | 타입 | 필수 여부 | 설명 |
| --- | --- | --- | --- |
| meeting_note | string | 필수 | 회의록 텍스트 전반 (예: 스크럼 회의 내용) |
| nickname | string | 필수 | 유저 혹은 임시 식별자 |
| project_id | int | 필수 | 프로젝트나 문서를 식별하기 위한 ID |
| position | string | 필수 | 유저의 포지션 |

</div></div>
<p data-start="1990" data-end="2011" class=""><strong data-start="1990" data-end="2011">Response (200 OK)</strong></p>
<pre class="overflow-visible!" data-start="2012" data-end="2341"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">json</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="복사"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>복사</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>편집</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"message"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"detailed_tasks_created"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"data"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span>
    </span><span><span class="hljs-punctuation">{</span></span><span>
      </span><span><span class="hljs-attr">"task_title"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"API 문서 작성"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"detail"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span>
        </span><span><span class="hljs-string">"API 엔드포인트 설계"</span></span><span><span class="hljs-punctuation">,</span></span><span>
        </span><span><span class="hljs-string">"Swagger 문서 작성"</span></span><span><span class="hljs-punctuation">,</span></span><span>
        </span><span><span class="hljs-string">"예시 응답 추가"</span></span><span>
      </span><span><span class="hljs-punctuation">]</span></span><span>
    </span><span><span class="hljs-punctuation">}</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-punctuation">{</span></span><span>
      </span><span><span class="hljs-attr">"task_title"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"시스템 테스트"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"detail"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span>
        </span><span><span class="hljs-string">"백엔드 테스트 케이스 작성"</span></span><span><span class="hljs-punctuation">,</span></span><span>
        </span><span><span class="hljs-string">"통합 테스트 자동화 구성"</span></span><span>
      </span><span><span class="hljs-punctuation">]</span></span><span>
    </span><span><span class="hljs-punctuation">}</span></span><span>
  </span><span><span class="hljs-punctuation">]</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2343" data-end="2352" class=""><strong data-start="2343" data-end="2352">오류 예시</strong></p>
<pre class="overflow-visible!" data-start="2353" data-end="2487"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">json</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="복사"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>복사</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>편집</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-comment">// 400</span></span><span>
</span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"message"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"invalid_request"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"data"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-literal"><span class="hljs-keyword">null</span></span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>

</span><span><span class="hljs-comment">// 500</span></span><span>
</span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"message"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"internal_server_error"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"data"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-literal"><span class="hljs-keyword">null</span></span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2489" data-end="2492" class="">
<h2 data-start="2494" data-end="2513" class="">3. 전체 구조 및 연동 흐름</h2>
<h3 data-start="2515" data-end="2528" class="">🔄 전체 플로우</h3>
<ol data-start="2530" data-end="2721">
<li data-start="2530" data-end="2565" class="">
<p data-start="2533" data-end="2565" class="">사용자가 프론트에서 회의록 업로드 (<code data-start="2553" data-end="2564">/ai/notes</code>)</p>
</li>
<li data-start="2566" data-end="2601" class="">
<p data-start="2569" data-end="2601" class="">백엔드 → 모델 API: 회의록 전달 및 키워드 추출 요청</p>
</li>
<li data-start="2602" data-end="2616" class="">
<p data-start="2605" data-end="2616" class="">키워드 수신 후 저장</p>
</li>
<li data-start="2617" data-end="2673" class="">
<p data-start="2620" data-end="2673" class="">백엔드 → 모델 API: 키워드를 바탕으로 상세 태스크 요청 (<code data-start="2655" data-end="2672">/ai/notes/tasks</code>)</p>
</li>
<li data-start="2674" data-end="2694" class="">
<p data-start="2677" data-end="2694" class="">상세 태스크 결과 수신 및 저장</p>
</li>
<li data-start="2695" data-end="2721" class="">
<p data-start="2698" data-end="2721" class="">프론트엔드에서 캘린더/태스크로 시각화 제공</p>
</li>
</ol>
<hr data-start="2976" data-end="2979" class="">
<h3 data-start="2981" data-end="2992" class="">✅ 기대 효과</h3>
<ul data-start="2994" data-end="3139">
<li data-start="2994" data-end="3067" class="">
<p data-start="2996" data-end="3012" class=""><strong data-start="2996" data-end="3012">확장성 / 유연성 확보</strong></p>
<ul data-start="3015" data-end="3067">
<li data-start="3015" data-end="3041" class="">
<p data-start="3017" data-end="3041" class="">LLM 모델만 업데이트하면 새로운 분석 가능</p>
</li>
<li data-start="3044" data-end="3067" class="">
<p data-start="3046" data-end="3067" class="">마이크로서비스 기반이라 장애 격리 가능</p>
</li>
</ul>
</li>
<li data-start="3068" data-end="3139" class="">
<p data-start="3070" data-end="3087" class=""><strong data-start="3070" data-end="3087">역할 분리 및 협업 효율</strong></p>
<ul data-start="3090" data-end="3139">
<li data-start="3090" data-end="3114" class="">
<p data-start="3092" data-end="3114" class="">백엔드 ↔ AI 팀 간 명확한 인터페이스</p>
</li>
<li data-start="3117" data-end="3139" class="">
<p data-start="3119" data-end="3139" class="">API 기반 통신으로 책임 구분 가능</p>
</li>
</ul>
</li>
</ul>
<hr data-start="3141" data-end="3144" class="">
<h2 data-start="3146" data-end="3161" class="">4. API 호출 예시</h2>
<h3 data-start="3163" data-end="3187" class="">🔹 <code data-start="3170" data-end="3181">/ai/notes</code> 호출 예시</h3>
<p data-start="3189" data-end="3200" class=""><strong data-start="3189" data-end="3200">Request</strong></p>
<pre class="overflow-visible!" data-start="3201" data-end="3410"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">http</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="복사"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>복사</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>편집</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-http"><span>POST /ai/notes HTTP/1.1
Content-Type: application/json

{
  "meeting_note": "user1: 백엔드 API 문서 작성 및 검토, 시스템 테스트, user2: LLM 모델 서칭...",
  "nickname": "user1",
  "project_id": 1,
  "position": "BE"
}
</span></code></div></div></pre>
<p data-start="3412" data-end="3424" class=""><strong data-start="3412" data-end="3424">Response</strong></p>
<pre class="overflow-visible!" data-start="3425" data-end="3563"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">json</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="복사"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>복사</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>편집</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"message"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"recommendations_created"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"data"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
    </span><span><span class="hljs-attr">"keywords"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-string">"API 문서 작성 및 검토"</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-string">"시스템 테스트"</span></span><span><span class="hljs-punctuation">]</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"domains"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"BE"</span></span><span>
  </span><span><span class="hljs-punctuation">}</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="3565" data-end="3568" class="">
<h3 data-start="3570" data-end="3600" class="">🔹 <code data-start="3577" data-end="3594">/ai/notes/tasks</code> 호출 예시</h3>
<p data-start="3602" data-end="3613" class=""><strong data-start="3602" data-end="3613">Request</strong></p>
<pre class="overflow-visible!" data-start="3614" data-end="3755"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">http</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="복사"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>복사</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>편집</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-http"><span>POST /ai/notes/tasks HTTP/1.1
Content-Type: application/json

{
  "keywords": ["API 문서 작성 및 검토", "시스템 테스트"],
  "position": "BE"
}
</span></code></div></div></pre>
<p data-start="3757" data-end="3769" class=""><strong data-start="3757" data-end="3769">Response</strong></p>
<pre class="overflow-visible!" data-start="3770" data-end="4110"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">json</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="복사"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>복사</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>편집</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"message"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"detailed_tasks_created"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"data"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span>
    </span><span><span class="hljs-punctuation">{</span></span><span>
      </span><span><span class="hljs-attr">"task_title"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"API 문서 작성 및 검토"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"detail"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span>
        </span><span><span class="hljs-string">"API 엔드포인트 설계"</span></span><span><span class="hljs-punctuation">,</span></span><span>
        </span><span><span class="hljs-string">"Swagger 문서 작성"</span></span><span><span class="hljs-punctuation">,</span></span><span>
        </span><span><span class="hljs-string">"예시 응답 추가"</span></span><span>
      </span><span><span class="hljs-punctuation">]</span></span><span>
    </span><span><span class="hljs-punctuation">}</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-punctuation">{</span></span><span>
      </span><span><span class="hljs-attr">"task_title"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"시스템 테스트 일정 계획"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"detail"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span>
        </span><span><span class="hljs-string">"백엔드 테스트 케이스 작성"</span></span><span><span class="hljs-punctuation">,</span></span><span>
        </span><span><span class="hljs-string">"통합 테스트 자동화 구성"</span></span><span>
      </span><span><span class="hljs-punctuation">]</span></span><span>
    </span><span><span class="hljs-punctuation">}</span></span><span>
  </span><span><span class="hljs-punctuation">]</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>



#  2. 모델 추론 성능 최적화 보고서

---

## 1. 개요 (Why)

### ● 서비스 개요 및 현재 모델 사용 방식
> 본 서비스는 LLM에 Vector DB를 연결하여 RAG 방식을 구현하고 있으며, Vector DB는 wiki DB로 구성되어 있습니다.  
> 사용자의 회의록이나 스크럼 데이터를 입력받아, Wiki 참고해 개인화된 `할 일 목록(To-do list)`과 상세 일정을 생성합니다.

### ● 추론 지연 및 자원 소모 문제점
> 복잡한 추론은 아니기 때문에 대형 모델은 불필요하며, 한국어 지원이 필수입니다.  
> 회의록을 분석하고 DB를 탐색한 뒤 상세 일정을 구성하는 과정에서 추론 지연이 발생할 수 있습니다.  
> DB 구축 및 조회 비용 또한 리소스에 부담을 줍니다.

### ● 최적화 필요성 및 기대 효과
> 빠르고 정확한 일정 생성을 위해 추론 속도를 개선해야 합니다.  
> 전문성 있는 답변을 유지하면서도 더 많은 요청을 동시에 처리할 수 있는 구조로 개선이 필요합니다.  
> 결과적으로 사용자 UX 향상 및 인프라 비용 절감이 기대됩니다.

---


## 2.  기존 모델 성능 분석 (Before)

| 모델명         | 평균 추론 시간 | GPU/CPU 사용률 | 메모리 사용량 |
|----------------|----------------|----------------|----------------|
| Gemma 3 4b     | 약 4~5초       | (측정 필요)     | (측정 필요)     |
| EXAONE 10.8b   | 최대 1분 이상  | (측정 필요)     | (측정 필요)     |


###  테스트별 입력 프롬프트

| 테스트 항목        | 프롬프트 내용                                                                 |
|-------------------|------------------------------------------------------------------------------|
| FullStack_test    | [웹페이지 구성] 세부 할 일들을 리스트 형식으로 작성해줘. 리스트만 보내고 다른 말은 하지마. |
| AI_test           | [데이터 분석 이상치를 탐지] 세부 할 일들을 리스트 형식으로 작성해줘 리스트만 보내고 다른 말은 하지마. |
| Cloud_test        | [AWS MYSQL 데이터베이스 구축] 세부 할 일들을 리스트 형식으로 작성해줘 리스트만 보내고 다른 말은 하지마. |



---
### 측정 지표

| 모델     | 테스트 종류       | 평균 추론 시간 (s) | VRAM 사용량 (MB) |
|----------|-------------------|--------------------|------------------|
| kanana 2b | FullStack_test    | 5.46               | 5018.62          | 
| kanana  2b | AI_test           | 4.17               | 5020.62          | 
| kanana   2b| Cloud_test        | 4.15               | 5020.62          | 
| gemma2  2b | FullStack_test    | 5.63               | 6108         | 
| gemma2   2b| AI_test           | 5.58               | 6118         | 
| gemma2  2b | Cloud_test        | 5.47               | 6108         | 
| yanolja  10.8| FullStack_test    | 256.98             | 9878       | 
| yanolja  10.8| AI_test           | 257.63             | 9878          | 
| yanolja 10.8 | Cloud_test        | 257.95             | 9878         |


###  요약 분석
- **Kanana**: 가장 낮은 추론 시간과 VRAM 사용량. 경량 모델로 적합.
- **Gemma2**: 성능은 준수하나 VRAM 소비가 크고 속도도 상대적으로 느림.
- **Yanolja**: 추론 시간이 과도하게 길고 VRAM 사용량도 매우 높음 → 실시간 서비스 부적합.

전체적으로 한국어는 잘 한다. 원하는 임무를 잘 수행하는지 판단하기 위해서는 더 많은 예시로 테스트 후 판단 할 예정

성능은 yanolja가 미세하기 좋아 보이지만 추론 시간이 너무 오래 걸린다.


---

## 3. 병목 요소 식별 및 분석

### ● 병목 원인 요약
- **모델 크기**: 대형 모델일수록 추론 시간이 증가하고, GPU 부하 발생
- **반복 요청 처리**: 동일 스크럼/회의록이 반복되면 중복 추론 발생
- **I/O 지연**: 다수 사용자가 동시에 요청 시, API 호출 대기 시간 발생

### ● 발생 위치 및 상세 설명
- 모델의 추론 과정 자체가 복잡하거나 과도하게 크면 GPU 자원 소모 심화
- 중복된 입력 데이터에 대한 캐싱 부재로 동일 연산 반복
- 비동기 처리 미흡으로 외부 DB 또는 API 호출 시 지연 누적

---

## 4. 최적화 전략 및 적용 계획

| 기법             | 설명                                                        | 기대 효과                                  |
|------------------|-------------------------------------------------------------|--------------------------------------------|
| 모델 경량화       | Quantization, Knowledge Distillation 등                   | 추론 속도 향상, 자원 절감                   |
| 결과 캐싱         | 유사 입력에 대해 미리 저장된 결과 반환                   | 반복 요청 처리 속도 향상                   |
| Streaming 출력   | 응답을 태스크 단위로 나눠 실시간 출력                    | 사용자 체감 속도 향상                      |
| 하드웨어 최적화   | CUDA 가속, TensorRT 적용, GPU Scale-up/out               | Throughput 향상, latency 감소              |
| Fine-Tuning      | 특정 도메인에 맞게 일부 파라미터만 학습하는 경량 튜닝     | 도메인 특화 정확도 향상, 리소스 절감       |
| RAG              | 외부 지식 기반 검색 + 생성 분리 구조                     | 정확한 일정 추천 + 모델 계산량 분산        |

---

## 5. 실험 변수 및 기준

| 항목          | 실험 기준 설명                                                                 |
|---------------|----------------------------------------------------------------------------------|
| 입력 유형     | ① 일반 회의록 ② 스크럼 텍스트 ③ 반복 입력 (캐싱 실험용)                         |
| 비교 항목     | 경량화 전 vs. 경량화 후<br>캐싱 없음 vs. 캐싱 적용<br>Streaming 없음 vs. 적용<br>Fine-Tuning 전 vs. 후 |
| 트래픽 조건   | 단일 요청 / 동시 요청 (10~20개)                                                  |
| 입력 길이     | 짧은 (5 문단)<br>중간 (5 문단)<br>긴 (10 문단 이상)                              |
| 출력 포맷     | 단일 to-do vs. 5개 이상의 태스크 포함된 복합 일정                                 |

---
## 6. 실험 측정 지표

| 지표 항목             | 설명                                                                 |
|----------------------|----------------------------------------------------------------------|
|  평균 추론 시간 (s)     | 입력에 대한 응답 생성까지 걸리는 평균 시간 (초 단위)                          |
|  VRAM 사용량 (MB)     | 추론 과정에서 사용된 GPU 메모리 용량                                     |
|  반복 요청 처리 속도   | 동일 입력에 대한 반복 요청 처리 시간 (캐싱 유무에 따라 비교)                  |
|  응답 품질 평가       | 출력된 일정이 요구사항에 얼마나 부합하는지, 세부 태스크 구체성 등               |
|  모델 정확도 향상     | Fine-Tuning 전후의 도메인 적합도 및 결과 정밀도 비교                         |
|  사용자 체감 응답 시간 | Streaming 도입 여부에 따라 사용자가 첫 응답을 인지하는 시간                    |
|  GPU 자원 효율성      | Throughput 대비 GPU 사용량 (단위 시간당 처리 요청 수 기준)                     |

---

## 7. 실험 절차 요약

| 단계     | 내용                                                                           |
|----------|----------------------------------------------------------------------------------|
| 1단계    | 회의록/스크럼 데이터 샘플 확보 (10~30개 유형별 구성)                              |
| 2단계    | 모델 환경 세팅: 원본 모델 / 경량화 모델 / 캐싱 서버 / Streaming 버전 구분         |
| 3단계    | 동일 입력에 대해 3~5회씩 반복 테스트 수행                                          |
| 4단계    | 지표별 평균값 및 편차 기록 (추론 시간, 메모리, GPU 등)                            |
| 5단계    | 결과 정리 후 표/그래프화하여 비교 분석                                            |
| 6단계    | 각 기법의 효과 및 실서비스 반영 가능성 판단                                        |

---

##  흐름도 (Mermaid)

```mermaid
flowchart TD
    A[서비스 최적화 필요성 인식] --> B[성능 저하 원인 분석]
    B --> C[병목 요소 식별 ]
    C --> D{개선 전략 선택}
    
    D --> D1[모델 경량화]
    D1 --> DD1[연산량을 줄여 모델 추론 속도 개선<br>경량 모델로 더 빠르게 응답]
    
    D --> D2[결과 캐싱 도입]
    D2 --> DD2[반복 추론 피하고<br>캐시된 결과 즉시 반환]

    D --> D3[Streaming 출력 도입]
    D3 --> DD3[중간 결과부터 순차 출력<br>사용자 응답 체감 속도 향상]

    D --> D4[GPU 하드웨어 최적화]
    D4 --> DD4[자원 확장 및 병렬 처리로<br>더 많은 요청을 빠르게 처리]
    
    D --> D5[Fine-Tuning]
    D5 --> DD5[특정 도메인에 맞게 일부 파라미터만 학습하는 경량 튜닝<br>정확도 올리면서 모델을 가볍게]

    DD1 & DD2 & DD3 & DD4 & DD5 --> E[실험 계획 수립]

    E --> F[입력 데이터 유형 구분]
    E --> G[트래픽 조건 시나리오 설계]
    E --> H[출력 유형 구분]

    F & G & H --> I[측정 지표 정의]
    I --> J[성능 실험 실행<br>모델별 3~5회 반복]

    J --> K[실험 결과 수집 및 평균/편차 기록]
    K --> L[표 및 그래프로 시각화]

    L --> M[개선 전후 비교 분석]
    M --> N{도입 여부 결정}
    N -->|효과적| O[실서비스 적용]
    N -->|미흡| P[다른 전략 재검토]
```

## 3. 모델 아키텍처
![Looper (1)](https://github.com/user-attachments/assets/8743ce82-aaea-469a-b870-10ac483921bf)
<hr data-start="157" data-end="160" class="">
<h2 data-start="184" data-end="197" class="">각 모듈 설명</h2>
<h3 data-start="199" data-end="235" class="">1. FastAPI – Task 추출 모듈 (LLM 기반)</h3>
<ul data-start="237" data-end="446">
<li data-start="237" data-end="273" class="">
<p data-start="239" data-end="273" class=""><strong data-start="239" data-end="245">책임</strong>: 회의록에서 주요 키워드 및 역할별 할 일을 추출</p>
</li>
<li data-start="274" data-end="375" class="">
<p data-start="276" data-end="285" class=""><strong data-start="276" data-end="285">주요 기능</strong></p>
<ul data-start="288" data-end="375">
<li data-start="288" data-end="320" class="">
<p data-start="290" data-end="320" class=""><code data-start="290" data-end="301">/ai/notes</code> 엔드포인트에서 회의록 텍스트 수신</p>
</li>
<li data-start="323" data-end="355" class="">
<p data-start="325" data-end="355" class="">사전 학습된 LLM을 통해 문장을 분해 및 태스크 분리</p>
</li>
<li data-start="358" data-end="375" class="">
<p data-start="360" data-end="375" class="">추출된 Task 리스트 반환</p>
</li>
</ul>
</li>
<li data-start="377" data-end="446" class="">
<p data-start="379" data-end="388" class=""><strong data-start="379" data-end="388">분리 이유</strong></p>
<ul data-start="391" data-end="446">
<li data-start="391" data-end="446" class="">
<p data-start="393" data-end="446" class="">LLM 추론은 리소스를 많이 사용하므로, 비즈니스 로직과 분리하여 성능 및 유지보수 효율성 향상</p>
</li>
</ul>
</li>
</ul>
<hr data-start="448" data-end="451" class="">
<h3 data-start="453" data-end="505" class="">2. FastAPI – 맞춤형 ToDo 생성 모듈 (LangChain + RAG 기반)</h3>
<ul data-start="507" data-end="743">
<li data-start="507" data-end="543" class="">
<p data-start="509" data-end="543" class=""><strong data-start="509" data-end="515">책임</strong>: 추출된 Task에 대해 역할별 맞춤형 작업 제안</p>
</li>
<li data-start="544" data-end="675" class="">
<p data-start="546" data-end="555" class=""><strong data-start="546" data-end="555">주요 기능</strong></p>
<ul data-start="558" data-end="675">
<li data-start="558" data-end="597" class="">
<p data-start="560" data-end="597" class=""><code data-start="560" data-end="576">/ai/notes/task</code> 엔드포인트를 통해 Task 입력 수신</p>
</li>
<li data-start="600" data-end="633" class="">
<p data-start="602" data-end="633" class="">LangChain + 전문가 DB를 통해 관련 문서 검색</p>
</li>
<li data-start="636" data-end="675" class="">
<p data-start="638" data-end="675" class="">Prompt Template + LLM을 통해 맞춤형 ToDo 반환</p>
</li>
</ul>
</li>
<li data-start="677" data-end="743" class="">
<p data-start="679" data-end="688" class=""><strong data-start="679" data-end="688">분리 이유</strong></p>
<ul data-start="691" data-end="743">
<li data-start="691" data-end="743" class="">
<p data-start="693" data-end="743" class="">LangChain, 벡터 검색 로직은 별도의 흐름과 최적화 대상이므로, 독립 모듈화가 필요</p>
</li>
</ul>
</li>
</ul>
<hr data-start="745" data-end="748" class="">
<h3 data-start="750" data-end="780" class="">3. Embedding → VDB (벡터 DB)</h3>
<ul data-start="782" data-end="1005">
<li data-start="782" data-end="823" class="">
<p data-start="784" data-end="823" class=""><strong data-start="784" data-end="790">책임</strong>: Wiki 입력 기반 문서를 벡터화하여 검색 가능하게 처리</p>
</li>
<li data-start="824" data-end="940" class="">
<p data-start="826" data-end="835" class=""><strong data-start="826" data-end="835">주요 기능</strong></p>
<ul data-start="838" data-end="940">
<li data-start="838" data-end="863" class="">
<p data-start="840" data-end="863" class="">프로젝트 생성 시 Wiki 입력 정보 등록</p>
</li>
<li data-start="866" data-end="898" class="">
<p data-start="868" data-end="898" class="">Embedding 모델을 통해 벡터화 → VDB에 저장</p>
</li>
<li data-start="901" data-end="940" class="">
<p data-start="903" data-end="940" class="">LangChain의 Retriever를 통해 유사 문서 검색에 활용</p>
</li>
</ul>
</li>
<li data-start="942" data-end="1005" class="">
<p data-start="944" data-end="953" class=""><strong data-start="944" data-end="953">분리 이유</strong></p>
<ul data-start="956" data-end="1005">
<li data-start="956" data-end="1005" class="">
<p data-start="958" data-end="1005" class="">벡터 검색은 LLM, ToDo 생성 로직과 독립된 데이터 흐름 → 별도 관리가 효율적</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1007" data-end="1010" class="">

## 모듈 간 인터페이스 설계

| 인터페이스 명        | Method | Endpoint                                | 요청 예시                                                                 | 응답 예시                                                                 |
|---------------------|--------|-----------------------------------------|---------------------------------------------------------------------------|---------------------------------------------------------------------------|
| 회의록 → Task 분리  | POST   | `/ai/notes`                             | `{ "meeting_note": "회의 내용..." }`                                      | `{ "tasks": ["Task1", "Task2"] }`                                         |
| Task → ToDo 생성    | POST   | `/ai/notes/task`                        | `{ "tasks": ["API 문서 작성"], "role": "FE" }`                            | `{ "todos": ["Swagger 문서 구조 설계", "API 테스트 코드 작성"] }`        |
| 전문가 DB 검색      | GET    | `/ai/experts/search?task=API+문서+작성` | `-`                                                                       | `{ "related_docs": ["FastAPI 문서화 가이드"] }`                          |



</div></div>
<hr data-start="1506" data-end="1509" class="">
<h2 data-start="1511" data-end="1531" class="">모듈화 설계로 기대되는 효과</h2>
<ul data-start="1533" data-end="1813">
<li data-start="1533" data-end="1601" class="">
<p data-start="1535" data-end="1601" class=""><strong data-start="1535" data-end="1547">병렬 개발 가능</strong><br data-start="1547" data-end="1550">
LLM, LangChain, Embedding 모듈 각각 독립적으로 개발 및 테스트 가능</p>
</li>
<li data-start="1603" data-end="1670" class="">
<p data-start="1605" data-end="1670" class=""><strong data-start="1605" data-end="1617">모델 교체 용이</strong><br data-start="1617" data-end="1620">
Prompt 구조 수정 혹은 LLM 교체 시, 다른 기능에 영향 없이 독립적 대응 가능</p>
</li>
<li data-start="1672" data-end="1737" class="">
<p data-start="1674" data-end="1737" class=""><strong data-start="1674" data-end="1695">서비스 안정성 및 유지보수 향상</strong><br data-start="1695" data-end="1698">
특정 모듈 장애 시 전체 시스템에 영향 주지 않도록 격리 운영 가능</p>
</li>
<li data-start="1739" data-end="1813" class="">
<p data-start="1741" data-end="1813" class=""><strong data-start="1741" data-end="1754">성능 최적화 가능</strong><br data-start="1754" data-end="1757">
리소스 사용량에 따라 모듈별 배포 전략 설정 가능 (예: LangChain만 GPU 서버에 할당)</p>
</li>
</ul>
<hr data-start="1815" data-end="1818" class="">
<h2 data-start="1820" data-end="1828" class="">요약</h2>
<ul data-start="1830" data-end="1998">
<li data-start="1830" data-end="1916" class="">
<p data-start="1832" data-end="1872" class="">두 개의 FastAPI를 중심으로 핵심 AI 기능을 <strong data-start="1861" data-end="1872">기능별로 분리</strong></p>
<ul data-start="1875" data-end="1916">
<li data-start="1875" data-end="1891" class="">
<p data-start="1877" data-end="1891" class="">LLM 기반 Task 추출</p>
</li>
<li data-start="1894" data-end="1916" class="">
<p data-start="1896" data-end="1916" class="">LangChain 기반 ToDo 생성</p>
</li>
</ul>
</li>
<li data-start="1917" data-end="1952" class="">
<p data-start="1919" data-end="1952" class="">각 모듈은 완전히 <strong data-start="1929" data-end="1949">독립적으로 배포, 교체, 확장</strong> 가능</p>
</li>
<li data-start="1953" data-end="1998" class="">
<p data-start="1955" data-end="1998" class="">명확한 경계 설정으로 <strong data-start="1967" data-end="1976">협업 효율</strong> 및 <strong data-start="1979" data-end="1990">서비스 확장성</strong>을 동시에 확보</p></li></ul>


## 2. 모델 버전 관리
> MLflow, DVC 등을 통한 모델 버전 관리 방법 설명
<br />

## 코드 품질 관리 도구
