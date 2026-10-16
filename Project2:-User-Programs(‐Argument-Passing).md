<html>
<body>
<!--StartFragment--><html><head></head><body><p>원문, 위키 번역, 우리 레포 코드 비교가 끝나서 정리를 쓰고 있어요.</p>
<h1>Project 2 정리: Introduction과 Argument Passing</h1>
<p>동료분 위키는 원문을 줄인 요약이라서 흐름 잡기에는 좋아요. 다만 구현할 때 필요한 세부 내용 몇 가지가 빠져 있어서, 그 부분을 원문에서 채워 넣었어요. 우리 레포(<code>pintos/</code>) 코드와 맞춰 본 내용도 함께 적었어요.</p>
<hr>
<h2>1. Introduction: 이번 프로젝트에서 하는 일</h2>
<h3>한 줄로 말하면</h3>
<p>지금 Pintos는 사용자 프로그램을 <strong>올려서 실행하는 것까지만</strong> 돼요. 프로그램이 화면에 출력하거나 파일을 열려면 OS에 요청해야 하는데, 그 통로인 <strong>시스템 콜</strong>이 아직 없어요. 이번 프로젝트는 이 통로를 만드는 작업이에요.</p>
<h3>Project 1과 달라지는 점</h3>

  | Project 1 | Project 2
-- | -- | --
테스트 코드 위치 | 커널 안에 같이 컴파일됨 | 별도의 사용자 프로그램 (가상 디스크에 넣어서 실행)
권한 | 커널 권한으로 뭐든 할 수 있음 | 사용자 권한이라 커널 메모리에 접근하면 죽음
구현 자유도 | 정해진 함수 인터페이스를 맞춰야 함 | 시스템 콜 규격만 지키면 커널 내부는 자유롭게 바꿔도 됨


<p>결과는 <code>RDI = 4</code>, <code>RSI = 0x4747ffc0</code>, <code>RSP = 0x4747ffb8</code>이에요.</p>
<blockquote>
<p>💡 우리 레포의 <code>USER_STACK</code>이 <code>0x47480000</code>이라서, <strong>원문 표의 주소가 우리 환경에서 실제로 나오는 값과 똑같아요.</strong> 디버깅할 때 <code>hex_dump()</code>로 찍어서 이 표와 비교하면 돼요. 위키 작성자분이 남긴 <code>USER_STACK</code> 메모가 바로 이 점을 가리켜요.</p>
</blockquote>
<h3>구현 요구사항</h3>
<ul>
<li>공백이 여러 개 연속돼도 공백 하나로 취급해요. <code>strtok_r()</code>을 쓰면 자연스럽게 해결돼요.</li>
<li>명령줄 길이 제한은 적당히 정해도 돼요. 예를 들면 한 페이지(4KB)예요. 참고로 <code>pintos</code> 유틸리티가 커널에 넘길 수 있는 건 128바이트까지예요.</li>
<li><code>strtok_r()</code> 사용법은 <code>lib/string.c</code>의 주석에 잘 나와 있어요.</li>
</ul>
<h3>우리 레포 코드에서 손댈 곳 (<code>userprog/process.c</code>)</h3>
<p>원문과 위키 어디에도 없지만, 실제 코드를 보면 이 부분들이 걸려요.</p>
<ul>
<li><strong><code>process_exec()</code>(164행)</strong>: 지금은 <code>load(file_name, &amp;_if)</code>에 명령줄 전체를 넘겨요. 그런데 <code>load()</code> 안의 <code>filesys_open(file_name)</code>(339행)은 <strong>첫 단어(프로그램 이름)만</strong> 받아야 해요.</li>
<li><strong><code>load()</code> 성공 후</strong>: <code>setup_stack()</code>이 <code>_if.rsp = USER_STACK</code>으로 맞춰 둬요(547행). 그 상태에서 위 순서대로 스택을 쌓고 <code>_if.R.rdi</code>, <code>_if.R.rsi</code>, <code>_if.rsp</code>를 설정하면 돼요.</li>
<li><strong>해제 순서</strong>: <code>palloc_free_page(file_name)</code>(183행)보다 <strong>먼저</strong> 인자를 스택에 복사해야 해요. 순서가 바뀌면 해제된 메모리를 읽게 돼요.</li>
<li><strong><code>process_create_initd()</code>(54행)</strong>: <code>thread_create(file_name, ...)</code>에 명령줄 전체가 스레드 이름으로 들어가요. 나중에 종료 메시지(<code>args-single: exit(0)</code>)를 찍을 때 이름이 틀어지므로, 여기도 <strong>첫 단어만</strong> 넘기도록 고쳐 두면 좋아요.</li>
<li>위키 FAQ에 나오는 증상도 기억해 두세요. <strong>모든 사용자 프로그램이 page fault로 죽는다면, 인자 전달부터 의심하세요.</strong></li>
</ul>
<hr>
<h2>요약</h2>
<p>Project 2의 목표는 <strong>사용자 프로그램이 시스템 콜로 OS에 일을 맡길 수 있게</strong> 만드는 거예요. 테스트는 이제 커널 밖에서 사용자 프로그램으로 돌기 때문에, 커널은 사용자가 넘긴 포인터를 <strong>절대 그대로 믿으면 안 되고</strong>, 파일 시스템은 <strong>락으로 감싸서</strong> 써야 해요.</p>
<p>첫 단계인 <strong>Argument Passing</strong>에서는 <code>process_exec()</code>가 명령줄을 공백으로 잘라 다음을 준비해요.</p>
<ul>
<li>사용자 스택에 <strong>문자열 → 8바이트 정렬 → NULL → argv 포인터(뒤에서부터) → 가짜 돌아갈 주소</strong> 순서로 쌓아요.</li>
<li><code>rdi = argc</code>, <code>rsi = argv</code>, <code>rsp = 맨 아래</code>로 설정해요.</li>
</ul>
<p>그러면 <code>_start(argc, argv)</code>가 평범한 함수 호출을 받은 것처럼 시작해요. 우리 레포에서는 <code>USER_STACK = 0x47480000</code>이라 원문 예시 표의 주소가 그대로 나오니, <code>hex_dump()</code>로 비교하면서 디버깅하면 돼요.</p></body></html><!--EndFragment-->
</body>
</html>