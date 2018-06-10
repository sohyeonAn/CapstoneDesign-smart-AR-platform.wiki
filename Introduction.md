# Introduction
Augmented Reality (AR) refers to the addition of a virtual reality to the state of reality. Particularly, augmented reality technology has a significance in that it can utilize existing images. AR technology has been used / studied in various fields such as broadcasting, games, medical, exhibition, and publicity since the late 1990s mainly in the United States and Japan. However, AR became popular among the public in the summer of 2016 with Pokemon GO service.

As of 2016, when the Pokemon GO was served, the VR / AR market is growing rapidly. In other words, various AR services have begun to be released, and various types of AR contents are being produced naturally. As the AR content explosively increases, a large amount of data is transferred from the user's local device to the server. Therefore, the problem of communication delay arises in the structure.

However, most recent AR-related research has focused on object recognition and content consumption. Therefore, this project points out the limitations of these existing researches and proposes a technology that can deliver AR content with minimized communication delay.

This project proposes a method of selecting the optimal type suitable for the user's network situation among various types of AR contents. Furthermore, the server and client design and implementation of the proposed solution were implemented. The technology is expected to be utilized in various AR services.
# Architecture
The content server stores MPD (Media Presentation Description) describing not only images and images but also detailed information of the contents.
MPD describes content suitable for network bandwidth and segment information for streaming in the case of video. The user compares the network bandwidth of the user with the bandwidth described in the MPD and selects a content suitable for the user from the content stored in the server. AR object recognition uses the Unity3D plugin provided by Vuforia. Here, Vuforia is the most widely used AR platform and can recognize images from 3D to multi-target.

<img src="https://raw.githubusercontent.com/sohyeonAn/CapstoneDesign-smart-AR-platform/master/architecture.png" >

## Scenario
When the user recognizes the recognition object, the content server is accessed through the DNS server, and the server transmits the MPD to the user. The user device receiving the MPD calculates the bandwidth of the current network using the size of the MPD and the time taken for the transmission. After comparing the measured bandwidth with the bandwidth described in the MPD, the content server requests the most appropriate content according to the current user's network situation.
## Network bandwidth measurement
MPD / latency(mpd down completion time - mpd down request time) 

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
<img src="https://raw.githubusercontent.com/sohyeonAn/CapstoneDesign-smart-AR-platform/master/demo.gif" >

## Testing Environment
* Windows10 
* Unity2018.1.0f2 personal(64bit)
*  Nodejs v8.11.2.0
* Android Device: Samsung Note8 Oreo
