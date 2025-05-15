## 0. 진행

2025.05.15 16:00 ~ 17:00 <br>
참가자: 전원<br>

## 1. 각자 역할분담 진행상태 및 PROGRESS REPORT

1. **민서**
- 가용시간 관련: 스프레드시트 기록 후 스크린샷
- stage2 맵 디자인
    
![Map2 Design-1](https://github.com/user-attachments/assets/be450557-f8c2-4220-8cb2-abd8fc925d5d)
    
    난이도에 따라 플레이어 자유도
    
    - level 관련 idea.
        - ladder랑 충돌하면 climb 애니메이션 출력하게
        - 계단은 그냥 올라가게
        - 환풍구
        - 건물 간 이동 방식 4가지 (duct, 다리, 크레인, 글라이딩)
- stage2 일부 small, big object 안내

결론:  스테이지2 지금 당장 가능성 모르겠음 +  월요일까지 유니티 팀 다른 업무 존재→ 월요일 회의에 다시 얘기

2. **민수**
- stage3 유니티 맵 시범 구현
    - 길 선택 퍼즐 요소
    - 시간 멈춤 스킬에 따른 특수 장애물 배치 (장애물 통과, 문 통과, …)

**사진 첨부하기!!!**

민서: 매시 콜라이더 사용하면 플레이어가 통과 가능한가?

민수: 확인해봐야 함.

- stage3 일부 object 안내

결론: 블렌더 팀이 매쉬 통과 가능한지 테스트 해보기

3. **병호**
- 맵 디자인 거의 완성 (PR 올림, 오늘까지 추가 예정)
- 플레이어 매시 + 애니메이션 적용해서 오늘 PR 올려놓을 계획
- 플레이 다 하면 70~80초 정도 (적, 배 배치)

4. **정윤**
- 스토리 컷씬 구현 완료
- 디자인 패턴 정리
   
    [[Design Pattern 방향성 정리](https://docs.google.com/document/d/1OLnwJyNJ9usVB0Vb6vdqf7_PU9oxjcsDbbVo19_bbeY/edit?usp=sharing)](https://docs.google.com/document/d/1OLnwJyNJ9usVB0Vb6vdqf7_PU9oxjcsDbbVo19_bbeY/edit?usp=sharing)
    

## 2. Git, FBX (prefab) 파일들 관련 workflow

git에 fbx 올리기

## 3. template

파일명, commit, PR template<br>

1. blender
    
    팀 의논 후 asset 파일명 관련 통일성 확보
    
2. unity
    
    프로젝트 제안서대로 commit 및 PR 올리기
    
    dev → main 머지할 때 제목 release 쓰기 (PM)
    
    PR template 관련 업데이트
    

## 4. 향후 계획 및 다음 SCRUM (2025.05.19 월요일)까지 역할분담

1. 민서
- object 마무리
- stage3 enemy 시작
- stage3

2. 민수
- small object 70~80%

3. 병호
- animation controller

4. 정윤
- PR template
- attack
- design pattern 문서 작성 ..