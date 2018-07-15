## Measuring and Optimizing HLS Performance


WWDC 2018 Measuring and Optimizing HLS Performance 세션을 요약 공유하고자 합니다. 


Intro
해당 세션은 크게, 
- HLS 스트리밍 QoS에 대한 기초적 용어 및 이해
- 객관적으로 HLS 스트리밍 QoS를 측정하는 법
- HLS 스트리밍 QoS문제의 조사 방법 및 해결방법

HLS 스트리밍 기본적인 구조



HLS QoS를 위한 KPI 설정방법




초기 재생 시간 
초기 재생을 위한 프로세스 (이미지)



재생 지연(stall) 횟수, 시간 확인
AVPlayerItemAccessLog를 이용해 지연횟수, 지연시간 및 실제 재생시간등을 확인 가능



HLS 퍼포먼스 개선하기 

- 초기재생 시간 줄이기
- 재생 지연 조사하기 
- 에러 조사하기 

초기 재생 시간 줄이기 
- AVAsset을 이용한 초기 재생 시간 줄이기 
  - 재생 누르기 전에 AVAsset 생성 및 프로퍼티 미리 로딩하기 
  - 암호화키도 미리 땡겨 놓기(AVContentKeySession이용)
- AVPlayer, AVPlayerItem을 이용해서 초기재생 시간 줄이기 
  - 버퍼링 전에 AVPlayerItem을 미리 세팅 
  - AVPlayer.rate을 AVPlayerItem 세팅전에 세팅하기 
  - 여러 플레이 아이템의 경우, AVQueuePlayer사용하기 
  - 여러 플레이 아이템의 경우, 다음 아이템 미리 플레이 큐에 넣어놓기 






For basic understand for HLS playback session, see a following image.
Anatomy of HLS sessionQuantifying the UX
First of all, you need find a problem before solve it. To find problem, you need to measure some metrics you defined.
What could be KPIs for HLS User Experience? Here's some KPIs addressed in the session.
5 KPIs for HLS Performance
Startup Time : Statup time per session
Stall count: Stall rate(normalized to duration watched - count/hour)
Stall duration: Stall duration to duration watched ratio
Indicated bitrate: Time-weighted indicated bitrate
Error: Playback failure percentage

Startup Time
Here's, every stages to startup media playback.
Stall count, Stall duration, Indicated bitrate
You can use AVPlayerItemAccessLog to measure KPIs
Playback Failure Percentage
Improving HLS Performance
Next step after defining KPIs, improve performance!
Reduce startup time
Investigate stalls
Investigate errors

the process of start playbackReduce startup time with AVAsset
you can reduce startup time by
Create and inspect AVAsset before user decides to play
Prefetch decryption keys(adopt AVContentKeySession)

Reduce startup time - AVPlayer and AVPlayerItem
you can reduce startup time by
set up AVPlayItem before buffering
set AVPlayer rate before setting player item

Reduce startup Time - AVPlayerItem Transition
you can reduce startup time by
use AVQueuePlayer to play multiple items
enqueue second AVPlayerItem in advance

Conclusion
In this article, I covered part of session(502) "Measuring and optimizing HLS performance "
Here's the summary of this article
Set KPIs for better UX of HLS
Find ways of measuring the metric of KPI
Reduce startup time (through changing configuration of avasset, avplayer - avplayeritem, avplayeritem transision)

On next article, we will take a look at how to investigate stalls and errors in HLS playback