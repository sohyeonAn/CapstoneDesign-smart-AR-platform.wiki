# ImageTarget 추가하기
새로운 ImageTarget을 추가하기 위한 방법을 설명합니다.<br/>
ImageTarget으로 설정하고 싶은 객체들을 자신의 Vuforia database에 미리 추가해 두어야합니다.

***
1. `Assets - Import Package - Custom Package` 를 선택하여 자신의 Vuforia database를 import 합니다.
2. Scene에 `Vuforia-Image` 를 추가합니다.
3. 추가한 ImageTarget을 선택하여 Inspector창의 `Image Target Behaviour`에서 `Database`를 자신이 import한 database로 바꾸고<br/> `Image Target`을 원하는 객체로 바꿉니다.
4. 추가한 ImageTarget를 선택하고 `3D Object-Plane`를 추가합니다.<br/>
*본 프로그램의 SampleScene에서 ImageTarget의 하위 오브젝트를 그대로 복사해도 됩니다. <br/>
복사를 해온 경우, 아래 7번을 생략합니다.
5. **Plane의 이름을 Database에 저장된 객체 이름과 같게 바꿔줍니다.**
6. ImageTarget에 `Asset/MyScripts/SelectContentType.cs` 를 드래그해 Inspector에 추가되도록 합니다.<br/>
혹은 Inspector창에서 `Add Component`를 클릭해 파일이름을 검색하여 추가합니다.
7. Plane에 `Asset/MyScripts/LoadImage.cs` 와 `StreamingVideo.cs`를 6과 같은 방법으로 추가합니다.
