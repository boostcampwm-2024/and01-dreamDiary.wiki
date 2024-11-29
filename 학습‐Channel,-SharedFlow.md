저희 프로젝트는 이벤트를 처리하는데 SharedFlow를 사용하지 않고 Channel을 사용했습니다.
각각이 어떠한 특징을 가지고 있는지 정리하고 왜 Channel을 사용했는지에 대한 것을 정리해보겠습니다.

### SharedFlow
SharedFlow는 HotStream입니다. 그래서 사용자가 구독하지 않아도 흐릅니다.


커뮤니티에서 저장버튼을 누르자마자 사용자는 홈으로 이동 -> 이벤트 발생했지만 구독이 해제되었기 때문에 
Collect되기전에 
백그라운드에서 이벤트가 발생하면 홈에 와있으면 그 이벤트가 유실됨
### Channel

collect가 collector를 안하면 그 이벤트를 가지고 있으면
우리 상황에서는 viewmodel 이 하나이기 때문에 1:1이여도 괜찮음

replay(1)
