## Commit

- **feat** : 새로운 기능을 추가하였을 때
- **fix** : 버그를 수정하였을 때
- **docs** : README 등 문서 내용을 변경하였을 때
- **style** : 들여쓰기, 세미콜론 등을 변경하였을 때
- **refactor** : 코드 리팩토링을 했을 때(기능의 변경은 없어야 한다.)
- **test** : test코드의 작성 및 수정이 이루어졌을 때
- **chore** : 외부 라이브러리 임포트 등의 작업을 완료했을 때

ex ) feat : 어쩌고저쩌고기능

## Git Flow

### Branchs

- main (release)
- develop (default) ← 여기에 PR
- feature/~
- hotfix

### Review

- 같은 파트에서 본인을 제외한 팀원 모두가 리뷰한다.
- approve가 되었다면 PR을 올린 사람이 merge한다.

## Issue

- 적절한 마일스톤에 이슈를 추가한다.
- 템플릿에 포함할 내용
    - 개발할 기능
    - (있다면) 참고 자료
    - 참고 자료 : [[https://velog.io/@yulhee741/Github-Issue-Templates으로-Issue-쉽고-체계적이게-작성해보기](https://velog.io/@yulhee741/Github-Issue-Templates%EC%9C%BC%EB%A1%9C-Issue-%EC%89%BD%EA%B3%A0-%EC%B2%B4%EA%B3%84%EC%A0%81%EC%9D%B4%EA%B2%8C-%EC%9E%91%EC%84%B1%ED%95%B4%EB%B3%B4%EA%B8%B0)](https://velog.io/@yulhee741/Github-Issue-Templates%EC%9C%BC%EB%A1%9C-Issue-%EC%89%BD%EA%B3%A0-%EC%B2%B4%EA%B3%84%EC%A0%81%EC%9D%B4%EA%B2%8C-%EC%9E%91%EC%84%B1%ED%95%B4%EB%B3%B4%EA%B8%B0)

## Pull Request Template

- 하나의 PR에 최대 300라인까지 변경하기
    - 반드시 지킬 필요는 없지만 너무 많은 코드를 작성하지 않도록 주의하기
- 이슈와 관련된 PR 올리기
- 템플릿에 포함할 내용
    - 해당 Issue 링크
    - [필수] 작업 요약
    - [선택] 실행 결과
    - [선택] 리뷰할 때 중점적으로 봐줬으면 좋을 점