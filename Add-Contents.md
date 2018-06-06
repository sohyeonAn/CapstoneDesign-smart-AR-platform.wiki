# Contents 추가하기
Contents 를 추가하기 위한 방법을 설명합니다.<br/>
Contents는 카메라로 마커(ImageTarget)를 인식 했을 경우, 마커 위에 보여지는 콘텐츠를 말합니다.

***
1. `Nodejs\resource` 폴더를 오픈합니다.
2. resource 폴더에 추가하기 원하는 contents를 업로드합니다.
3. **ImageTarget의 이름과 동일한 이름으로 txt 파일을 만듭니다.**
4. 같은 폴더에 있는 `Toreta.txt`파일의 내용을 복사해 붙여넣습니다.
5. ` <Representation id="1" mimeType="video/mp4"...>`<br/>
`   <BaseURL>toreta_vid.mp4</BaseURL>`<br/>
위의 형식에서 `<BaseURL>`의 내용을 contents의 파일명으로 수정합니다. 이 때, 확장자까지 써주어야 합니다.<br/>
 `mimeType="video/.."`에 동영상인 콘텐츠,  `mimeType="Image/.."`에 이미지 콘텐츠의 파일명을 써줍니다.<br/>
6. 서버를 실행하고 ImageTarget을 카메라로 인식하여 테스트 합니다.

