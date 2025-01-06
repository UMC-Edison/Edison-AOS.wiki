### Git Flow
![image](https://github.com/user-attachments/assets/d6b3a61e-0c09-4035-ba1f-67d1a3216352)

## main branch
무결한 브랜치
<br/>최종적으로 출시가 완료된 코드들이 반영되는 브랜치

## develop branch
개발 완료된 코드들이 합쳐지는 브랜치
<br/>base branch는 main branch에서 파생된다

## release branch
develop branch에서 파생되어 출시를 하기 위한 브랜치
<br>앱 스토어에 출시가 완료되면 main branch로 병합된다

## feature branch
develop branch에서 파생되어 개별 기능을 개발하는 브랜치
<br/>기능별 개발이 완료되면 develop 브랜치로 병합된다

## fix branch
develop branch에서 파생되어 자잘한 오류 및 버그들을 수정하는 브랜치
<br/>수정이 완료되면 develop 브랜치로 병합된다

## refactor branch
리팩토링이 필요할 경우 develop branch에서 파생되어 구조 수정 및 코드 수정이 이루어지는 브랜치
<br/>수정이 완료되면 develop 브랜치로 병합된다

## hotfix branch
출시가 완료된 버전에 오류가 발견되었을 때 급히 수정하기 위한 브랜치
<br/> main branch에서 파생되며 오류가 해결되면 main branch 병합된 후 develop branch에 반영된다