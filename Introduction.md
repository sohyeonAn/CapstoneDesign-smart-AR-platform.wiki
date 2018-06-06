# Introduction
증강현실(Augmented Reality, 이하 AR)은 현실의 상태에 추가적으로 가상의 것을 포함하는 것을 말한다. 특히, 증강현실 기술은 기존의 이미지를 활용할 수 있다는 점에서 의의가 있다[1]. AR 기술은 1990년대 후반부터 미국, 일본, 등을 중심으로 방송, 게임, 의료, 전시, 홍보 등 다양한 분야에서 활용/연구 되었다[2]. 하지만 AR이 대중들에게 큰 인기를 얻게 된 것 은 2016년 여름, 포켓몬 GO가 서비스되면서이다.

포켓몬GO가 서비스된 2016년을 기준으로 VR/AR 시장 규모가 급격하게 증가하고 있다. 즉, 다양한 AR 서비스가 출시되기 시작하였고 자연스럽게 다양한 타입의 AR 콘텐츠가 생산되기 시작하였으며, AR 콘텐츠가 폭발적으로 증가함에 따라 방대한 양의 데이터를 사용자의 로컬 디바이스에서 서버로 옮기게 되었다. 그렇기 때문에, 해당 구조에서는 통신 지연 문제가 발생할 수 밖에 없게 된다. 

하지만 최근 대부분의 AR 관련 연구는 객체 인식, 콘텐츠 소비 방식에 초점이 맞추어져 있다. 따라서, 본 프로젝트는 이러한 기존 연구의 한계점을 지적하며, 통신 지연을 최소화하여 AR 콘텐츠를 전달 할 수 있는 기술을 제안하고자 한다. 

본 프로젝트는 다양한 타입의 AR 콘텐츠들 중에서 사용자의 네트워크 상황에 알맞은 최적의 타입을 선택하는 방안을 제안한다. 나아가 제안된 방안의 구체적인 서버 및 클라이언트 설계 및 구현을 실시하였다. 해당 기술은 다양한 AR 서비스에서 활용 될 것으로 기대한다.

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
