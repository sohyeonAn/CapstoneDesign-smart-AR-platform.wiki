# Architecture
콘텐츠 서버에는 영상과 이미지뿐 아니라 해당 콘텐츠들의 상세정보가 서술되어 있는 MPD (Media Presentation Description)가 저장되어있다. 
MPD에는 네트워크 대역폭에 적절한 콘텐츠와 영상의 경우 스트리밍을 위한 세그먼트 정보가 서술되어 있다. 사용자는 자신의 네트워크 대역폭과 MPD에 서술되어 있는 대역폭을 비교하여 서버에 저장된 콘텐츠 중 현재 자신에게 적절한 콘텐츠를 선택하게 된다. AR 객체 인식은 Vuforia에서 제공하는 Unity3D 플러그인을 사용하였다. 여기서, Vuforia는 가장 널리 사용되고 있는 AR 플랫폼으로 이미지에서부터 3D, 멀티 타겟까지 인식이 가능하다.

<img src="https://raw.githubusercontent.com/sohyeonAn/CapstoneDesign-smart-AR-platform/master/architecture.png" >

## Scenario
사용자가 인식 객체를 인식하게 되면 DNS 서버를 통해 콘텐츠 서버에 접근하게 되며 해당 서버는 사용자에게 MPD를 전송하게 된다. MPD를 받은 사용자의 디바이스는 MPD의 크기와 전송에 걸리는 시간을 이용하여 현재 네트워크의 대역폭을 계산한다. 이후 현재 측정된 대역폭과 MPD에 서술된 대역폭을 비교하여 현재 사용자의 네트워크 상황에 가장 적절한 콘텐츠를 콘텐츠 서버에 요청하게 된다.

## 네트워크 대역폭 측정
MPD / latency(mpd다운 완료 시간 - mpd 요청 시간) 

            UnityWebRequest www = new UnityWebRequest(myUri);
		www.downloadHandler = new DownloadHandlerBuffer();

		System.DateTime start = System.DateTime.Now;
		Debug.Log (start);

		yield return www.SendWebRequest();

		if (www.isNetworkError || www.isHttpError) {
			Debug.Log (www.error);
		} else
            {
			System.DateTime curr = System.DateTime.Now;
			System.TimeSpan dateDiff = curr - start;

			bandwidth = www.downloadedBytes*8 / (dateDiff.TotalMilliseconds / 1000);
            }



## Demo
<img src="https://raw.githubusercontent.com/sohyeonAn/CapstoneDesign-smart-AR-platform/master/image_test.png" width="250" height="400" >

## 테스트 환경
* Windows10 
* Unity2018.1.0f2 personal(64bit)
*  Nodejs v8.11.2.0
* Android Device: Samsung Note8 Oreo
                UnityWebRequest www = new UnityWebRequest(myUri);
		www.downloadHandler = new DownloadHandlerBuffer();

		System.DateTime start = System.DateTime.Now;
		Debug.Log (start);

		yield return www.SendWebRequest();

		if (www.isNetworkError || www.isHttpError) {
			Debug.Log (www.error);
		} else
                {
			System.DateTime curr = System.DateTime.Now;
			System.TimeSpan dateDiff = curr - start;
                        bandwidth = www.downloadedBytes*8 / (dateDiff.TotalMilliseconds / 1000);
                }
## Demo
<img src="https://raw.githubusercontent.com/sohyeonAn/CapstoneDesign-smart-AR-platform/master/image_test.png" width="250" height="400" >

## 테스트 환경
* Windows10 
* Unity2018.1.0f2 personal(64bit)
*  Nodejs v8.11.2.0
* Android Device: Samsung Note8 Oreo