테이블 구조


meaning

- id 
- meaning - varchar(500) 
- created 
- word_id 
- author_id 
- [source]
- [relation]
- [context] - text



세계에도 연관 세계를 넣을까?
혹은 부모자식관계?

## 공사중

화면 구성
world
메인화면 - world 선택 스크롤
단어 생성 - world 지정 스크롤
뜻 생성 - world 지정 스크롤

world 선택시 - world에 해당하는 뜻이 있는 단어들만 보여줌. + world에 해당하는... 단어?

- 뜻에 world 선택시 단어에 대한 world 관계도 추가? - 추후 수정이 어렵다
- world 테이블에 뜻 id 혹은 단어 id를 지니게 해서 or로 묶기?
- 그냥 단어를 world마다 여러개 만들도록 하기? 단어 id가 달라지는 것.


