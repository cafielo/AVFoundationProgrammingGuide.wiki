## Measuring and Optimizing HLS Performance


WWDC 2018 Measuring and Optimizing HLS Performance 세션을 요약 공유하고자 합니다. 

![1 eaqkft83svh2k8z8jq_pmg-2](https://user-images.githubusercontent.com/5119286/42735317-986d7152-888c-11e8-9c14-b4dae4cb0a68.png)

<br/>

### Intro  
해당 세션은 크게, 
- HLS 스트리밍 QoS에 대한 기초적 용어 및 이해
- 객관적으로 HLS 스트리밍 QoS를 측정하는 법
- HLS 스트리밍 QoS문제의 조사 방법 및 해결방법
<br/>

### HLS 스트리밍 기본적인 구조
![1 bssl6uef5uklh_u7j0mckw](https://user-images.githubusercontent.com/5119286/42735321-aa044bca-888c-11e8-920b-3afde858f899.png)
<br/>

### HLS QoS를 위한 KPI 설정방법
5가지 HLS 퍼포먼스 KPI
- 초기 재생 시간 
- 지연 재생 횟수
- 지연 재생 시간
- 비트레이트 
- 에러 
<br/>


### 초기 재생 시간   
초기 재생을 위한 프로세스  
![1 2lndtcjlfvnrc6hdy5eugg](https://user-images.githubusercontent.com/5119286/42735323-b45988c4-888c-11e8-8520-98fa8b3903eb.png)
<br/>


### 재생 지연(stall) 횟수, 시간 확인
- AVPlayerItemAccessLog를 이용해 지연횟수, 지연시간 및 실제 재생시간등을 확인 가능
![1 qikoozghtzw7c077cvm9vq](https://user-images.githubusercontent.com/5119286/42735327-bc7302ec-888c-11e8-89a9-5f45592aa059.png)
<br/>


### HLS 퍼포먼스 개선하기 

- 초기재생 시간 줄이기
- 재생 지연 조사하기 
- 에러 조사하기 
<br/>

#### 초기 재생 시간 줄이기 
![1 ks4qwowiyfp7jycfysmpkw](https://user-images.githubusercontent.com/5119286/42735330-cdf237fe-888c-11e8-851d-9b55a6e43cf6.png)

- AVAsset을 이용한 초기 재생 시간 줄이기 
  - 재생 누르기 전에 AVAsset 생성 및 프로퍼티 미리 로딩하기 
  - 암호화키도 미리 땡겨 놓기(AVContentKeySession이용)
- AVPlayer, AVPlayerItem을 이용해서 초기재생 시간 줄이기 
  - 버퍼링 전에 AVPlayerItem을 미리 세팅 
  - AVPlayer.rate을 AVPlayerItem 세팅전에 세팅하기 
  - 여러 플레이 아이템의 경우, AVQueuePlayer사용하기 
  - 여러 플레이 아이템의 경우, 다음 아이템 미리 플레이 큐에 넣어놓기 
<br/>









### 재생 지연 조사하기 
- AVPlayerItemPlaybackStalled 노티걸기 
![1 d1fm0gwchh4fonm-1hyv_q](https://user-images.githubusercontent.com/5119286/42735452-0f71cefe-888f-11e8-8c06-b509ad0cc6c5.png)

- AVPlayerItem.isPlaybackLikelyToKeepUp 확인
<img width="1367" alt="screen shot 2018-07-16 at 12 30 42 am" src="https://user-images.githubusercontent.com/5119286/42735471-9cd598ca-888f-11e8-831b-8277f1d893c9.png">

- AVPlayerItemErrorLog, AVPlayerItemAccessLog 확인 
<img width="1374" alt="screen shot 2018-07-16 at 12 30 52 am" src="https://user-images.githubusercontent.com/5119286/42735477-bebe506c-888f-11e8-9282-1f09ab4005f7.png">
<br/>

#### 재생 지연을 위해서 (컨텐츠 서버가 해야 할일)
- 전체 비트레이트 셋을 제공
- 미디어 플레이리스트, 세그먼트, 키를 지연없이 전달
- live 플레이리스트를 타겟시간에는 업데이트 시키기 
- 플레이 리스트간에 시퀀스가 비연결되는 지점 동기화하기 
- 서버사이드 실패는 확실히 넘기기 
<br/>

### 스트리밍 에러 조사
- AVPlayerItemErrorLog 확인
  - error 커멘트에 상세 내용 나옴 
![1 zu_sxrvo9skpdn89d-xbbq](https://user-images.githubusercontent.com/5119286/42735455-1702f38c-888f-11e8-8cb6-b6318f4db4b8.png)
- AVPlayerItem, AVPlayer의 status 확인후, AVPlayerItemError 확인
  - AVPlayerItem.Error는 재생을 종료시키고, 플레어 큐에서 아이템을 제거 시킴 
<br/>


