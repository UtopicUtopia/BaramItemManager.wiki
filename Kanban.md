# Introduction
이 문서는 kanban 보드 사용에 대해 정리합니다.

# Kanban
Kanban은 Agile에서 사용하는 작업 프로세스 관리 툴입니다.
Kanban은 다음과 같은 철학을 갖고 있습니다.

- 작업흐름을 시각화하라
- 일을 작은 조각으로 나누고, 카드에 각 항목을 기입한 후 벽에 붙인다. 
- 이름이 부여된 열을 사용하여 각 항목이 작업흐름의 어디에 있는지 표시한다.
- WIP(Working in Progress)개수를 제한하라. 각 작업의 흐름상태 별로 작업주인 항목을 얼마나 허용할 것 인지확실한 수치를 부여한다.
- 리드타임(한 항목을 완료하는데 소요되는 평균시간, 이른바 사이클타임)을 측정하고, 리드타임을 가능한 한 짧고 예측가능하게 만들 수 있도록 프로세스를 최적화 한다.

# 우리 프로젝트에서 Kanban
우리프로젝트에서는 [Waffle.io](https://waffle.io/Team-J11/BaramItemManager)를 통해 Kanban 보드를 관리합니다.
## 항목 설명
### Backlog
Backlog는 우리가 해야 할 일의 목록을 적어놓는 곳입니다.  
직접 개발할 기능, 연구, 버그 등 모든 할일을 적습니다.  
작업자를 지정한후 Ready로 옮깁니다.

### Ready
Ready는 Backlog에서 작업할 사용자가 정해 졌을때 이동되는 곳입니다.  
작업자는 자기가 할일을 확인한 후 일을 시작할 때 In Progress로 옮깁니다.

### In Progress
In Progress는 작업자가 현재 작업을 하고있을 때 이동되는 곳입니다.  
이곳에서 모든 작업이 끝나면 **Pull Request**를 하고, 코드리뷰를 받습니다.  
코드리뷰를 받은 후에 팀장이 In Progress를 Done으로 옮깁니다.

### Done
Done은 In progress에서 코드리뷰를 마친후에 팀장이 옮깁니다.  
Done 으로 옮겨진 issue는 자동으로 close 됩니다. 
