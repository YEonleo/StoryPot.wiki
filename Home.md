가천대학교 2022 3-1 졸업작품 "Story-Pot" 조입니다

# 개발 동기
![image](https://user-images.githubusercontent.com/67195557/174062428-a5b03cb9-a7fc-4986-8c8e-9f821da46817.png)
***
최근 유튜브와 같은 플랫폼을 통해 많은 사람들이 자신만의 컨텐츠를 제작하여 게시를 하고 있습니다.
이러한 컨텐츠를 제작할 때 스토리보드를 작성하게 됩니다. 스토리보드란 자신이 만들고자 하는 컨텐츠를 미리 그려봄으로써 촬영을 하거나 편집을 할 때 자신의 생각대로 결과물을 도출해 내기 위하여 작성을 합니다. 그러나 스토리보드 작성이 생각처럼 쉽지는 않습니다. 우선 자신의 생각을 그림으로 표현한다는 것이 생각보다 어려운 작업이며, 모든 컷을 혼자 만들 경우 시간이 오래 걸립니다. 이를 다른 전문 콘티 업체에 맡긴다 할 지라도 비용이 많이 든다는 문제점이 있습니다. 
이에 저희는 생각을 입력하면 이를 그림으로 표현하여 자동으로 스토리보드를 작성하는 프로그램을 개발하려고 합니다.             
이 프로그램을 개발함으로써 난독증이 있어서 글을 읽고 쓰는데 어려움을 겪는 환자에게 이미지로 이해를 도울 수 있고, 일반 대중들에게 전체적인 스토리 이해를 편하고 간결하게 할 수 있도록 돕기 위해 일러스트 예시를 보여줄 수 있습니다.

# 개발 방향
![image](https://user-images.githubusercontent.com/105867034/207573590-3d2d9f81-613f-416b-9810-00822239747d.png)
## Step1
### Input document
자신이 만들고자 하는 컨텐츠를 '소설, 신문, 드라마'와 같은 형태의 text로 입력을 넣어줍니다.

## Step2
### [Pre] Using survey result
![image](https://user-images.githubusercontent.com/105867034/207574736-e6c3349b-1178-430c-95a6-16f7858eaae9.png)
1) 각각의 카테고리에 어울리는 스타일(화풍)을 결정하고 평가한 뒤,             
2) 선별된 이미지가 추출 요약한 내용을 잘 반영하는지 설문조사하는 과정입니다.

### Analogy style
스토리보드를 작성할 때 일관성 있는 배경과 인물을 그리기 위해서 메인이 되는 배경의 시대, 장소 등을 선택하고 인물의 특징을 선택합니다.             
화풍(Oriental, Oil painting, Black and white, Fantasy, Vivid, Sketch ... etc.)에 따라서 각각 다른 이미지 결과가 출력됩니다.                      
![image](https://user-images.githubusercontent.com/105867034/207576077-767c70b2-5e19-4380-82a7-cd9a09455ea3.png)                 
Stable Diffusion을 사용해 출력한 결과입니다. 이 Diagram에서는 News -> Black and white / Fairy tale & Narration -> Oil painting 이 어울리는 것을 확인할 수 있습니다.

### Extract Summarize            
![image](https://user-images.githubusercontent.com/67195557/174067827-9d6953dc-545e-4a8f-beac-28a7461548f4.png)
이미지 출처:https://openai.com/blog/summarizing-books/

미사어구나 추상적인 단어가 너무 많이 들어갈 경우 모델이 명확한 그림을 그려내기가 어렵습니다. 이를 해결하기 위해 핵심 내용만을 간추리기 위하여 요약을 사용합니다. 

또한 핵심 키워드를 사용하여 문장을 요약하기 위하여 추출 요약과 생성 요약중 추출 요약의 방식을 사용하였습니다.                
![image](https://user-images.githubusercontent.com/105867034/207577924-207a539c-7e50-46b0-aa48-bcc7453c793e.png)

### Choose Style
![image](https://user-images.githubusercontent.com/67195557/174069108-9da58097-1ca4-4421-914c-a1acd01f0807.png)
그림을 그려주는 DALL-E모델의 경우 그림의 화풍을 지정해 줄 수 없습니다. 따라서 랜덤하게 그려지는 화풍을 GAN(Generative Adversarial Networks)을 사용하여 비슷한 화풍으로 통일을 시켜줍니다.


> KoBART (NLP Summarize) and T5 v1.1

***

BART(Bidirectional and Auto-Regressive Transformers)는 입력 텍스트 일부에 노이즈를 추가하여 이를 다시 원문으로 복구하는 autoencoder의 형태로 학습이 됩니다. 한국어 BART(이하 KoBART) 는 논문에서 사용된 Text Infilling 노이즈 함수를 사용하여 40GB 이상의 한국어 텍스트에 대해서 학습한 한국어 encoder-decoder 언어 모델입니다

저희는 이중 KoBART의 5개 기능중 Summarization 기능을 사용하여 저희의 입력받은 텍스트들을 요약할 예정입니다.
이외에도 KoBart와 비슷하지만 더 좋은 정확도를 보이는 T5 v1.1 모델을 사용하여 추출 요약을 진행한 후 성능비교를 해보았습니다.

## KoBART Summarization에 임의의 뉴스를 요약한 예시

<img width="792" alt="스크린샷 2022-06-16 15 43 22" src="https://user-images.githubusercontent.com/90837906/174008440-946c8ef1-555c-4e79-b58c-fdc7c53bb8ff.png">
<img width="748" alt="스크린샷 2022-06-16 15 43 54" src="https://user-images.githubusercontent.com/90837906/174008459-c6547927-adf6-4de7-8b59-ac821d8d20c3.png">


Reference: https://github.com/SKT-AI/KoBART

> DALL-E (Draw)

***


DALL·E Flow는 Text Prompt 에서 고화질 이미지를 생성하기 위한 대화형 WorkFlow 입니다.
저희는 DALL-E Flow를 이용하여 저희가 원하는 스토리보드의 컷씬을 생성해 낼것입니다.

DALL-E Flow를 이용하여 Colab을 돌렸을때 단계별로 추출되는 값을 보면 
먼저 DALL-E 첫번째 단계로 
## Paddington bear as Austrian emperor in antique black white photography 입력하였을때 4개의 이미지를 추출

![Unknown-1](https://user-images.githubusercontent.com/90837906/174011980-9339fe91-cea2-4a4a-8fc8-d53972107f01.png)

## 추출된 값중 마지막 이미지를 GLID-3XL 이용하여 이미지 보정을
![Unknown-2](https://user-images.githubusercontent.com/90837906/174012392-f630d42b-9227-4400-855f-90d4d60bb10b.png)

## 최종적으로 해상도를 높여 출력
![Unknown](https://user-images.githubusercontent.com/90837906/174012248-c0989093-7944-4822-a990-5fc377680546.png)

이와같이 일련의 과정을 걸쳐 저희가 원하는 이미지값을 출력합니다.


Reference: https://github.com/jina-ai/dalle-flow
> GAN(Generative Adversarial Networks) Deep Dream
저희가 위에서 생성되어진 이미지를 기반으로 동일한 화풍을 변경하기위해 GAN중 Deep Dream을 이용할 예정입니다.

## 고흐 스타일에 DALL-E에서 생성된 이미지를 넣은경우
![ripksq_b451a5e5720c10259f938813592123393c2c26ea](https://user-images.githubusercontent.com/90837906/174015831-4521aaf4-bdd0-484b-bc98-652a652b5015.png)

-------------------------------------------------
# 예상되는 결과
## 1) 개발에 소요되는 시간 감소
사람들이 손으로 해야 하는 작업을 자동으로 진행해 줌으로서 시간이 절약됩니다.
## 2) 개발에 소요되는 비용 감소
인건비를 줄여 개발에 드는 비용이 절약됩니다.
## 3) 미래의 높은 활용가치
광고, 웹툰, 일러스트 등 다양한 2차 창작물로의 활용이 가능합니다.

# SWOT
## Strength / Weakness / Opportunities / Threats
![image](https://user-images.githubusercontent.com/105867034/174081665-c73f2306-8781-49c8-9467-fc1ac66228bd.png)
### [Strength] 
- 우리가 학교에서 배운 내용을 바탕으로 도구들을 간단히 하여 사용할 수 있다.
- DALL-E의 기본적인 함수 및 기능을 적용할 수 있다.
### [Weakness]
- 여러가지 종류의 도구 및 소스들을 통일성있게 연결하고 합병하는 과정이 필요하다.
### [Opportunity]
- 사용자의 개인적인 설정에 따라 요약 방법의 기준을 변경할 수 있다. (문장 개수, 분위기 등)
### [Threat]
- 몇몇 DALL-E의 도구들(또는 그외 기술들)을 사용할 수 없게 막아두거나 비용이 발생할 수 있다.
- 아니면 우리의 지식과 실력으로 활용할 수 없는 기술일 가능성이 있다.

# Plan
## From 3-1 to 4-1
![image](https://user-images.githubusercontent.com/105867034/174082022-7f78845b-d839-4cb9-9f99-21e73c932cab.png)
### 3-1
- 아이디어 도출, 기본적인 설계단계
### 여름방학
- 요구되는 기본적인 기술학습 (머신러닝 알고리즘, 파이토치 등)
- 데이터셋 수집
### 3-2
- NLP 모델 개발 (추출요약, 우리만의 함수들), DALL-E 학습(트레이닝)
### 겨울방학
- 디버깅, 함수 추가 및 수정
### 4-1
- 마무리 과정, 자료정리, 프로젝트의 SWOT 정리

# 역할분담
## 김용겸, 류상연, 차원우, 이서빈
![image](https://user-images.githubusercontent.com/105867034/174082265-49911966-ff4a-4788-9d4c-d318df305382.png)

# 참고문헌
![image](https://user-images.githubusercontent.com/105867034/174086613-c83696fe-fa46-4b9e-affe-198dd4a20899.png)








