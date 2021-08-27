# [모두 컴퍼니] TypeScript를 활용한 Todo List 기능 구현 시연 영상

## 1. Todo 항목 등록하기
- 입력 시 `할 일`과 `완료 목표일`, `중요도`를 전부 기입하여 todo를 생성한다.

![1](https://user-images.githubusercontent.com/65386533/131152353-56a66b01-f43b-4c22-ba7e-218b52d518b5.gif)

- 기입되지 않은 항목이 있다면, 경고 메시지가 뜬다.

![1-1](https://user-images.githubusercontent.com/65386533/131153249-46dd80df-b2f6-4fd5-8bfe-4f79f2ec95d2.gif)

## 2. Todo 항목 삭제하기
- 'Done(완료된 항목)'에 휴지통 아이콘을 누르면 항목이 삭제된다.
- 'Todo(진행할 항목)'나 'InProgress(진행 중인 항목)'을 삭제하려고 하면 경고 모달창이 뜬다.

![2](https://user-images.githubusercontent.com/65386533/131152589-95291769-bb8d-40ef-a04d-99e2d59af070.gif)

## 3. Todo 항목 제목 수정 및 메모 추가
- 항목을 클릭하면 상세 모달창이 뜨고, 생성일&수정일, 제목 및 메모, 완료 목표일을 볼 수 있다.
- 제목과 메모창을 '더블 클릭'하면 편집을 할 수 있다.
- 수정하면 수정되는 날의 날짜가 수정일로 반영된다.

![5](https://user-images.githubusercontent.com/65386533/131152329-6c2f69e3-e275-4a0b-91bd-086d1c91d44e.gif)

## 4. Todo 항목 필터링하기
- 완료 목표일이 임박한 목록만을 필터링한다.
- 중요도(높음, 보통, 낮음) 순으로 필터링한다.

![3](https://user-images.githubusercontent.com/65386533/131152319-187c2d82-680e-4cc2-a806-34c4efa45d30.gif)


## 5. Drag & Drop
- 항목들을 'Todo', 'InProgress', 'Done' 컬럼으로 드래그하여 이동할 수 있다.
- 이동하게 되면 이동되는 날의 날짜가 수정일로 반영된다.

![4](https://user-images.githubusercontent.com/65386533/131152324-848e6c13-f1c1-4a39-b9e0-082e6603b8d6.gif)


## 6. 전체 지우기 & 더미 데이터 불러오기
- 전체 지우기 버튼을 누르면 전체 항목을 지울 수 있으며, 모달로 한번 확인 후에 삭제를 진행한다.
- 더미 데이터 불러오기 버튼을 누르면, 테스트 할 수 있는 항목들을 불러온다.
![6](https://user-images.githubusercontent.com/65386533/131152333-e82ab4ae-eee0-4c17-8554-5fdae05d6529.gif)
