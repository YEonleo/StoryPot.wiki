가천대학교 2022 3-1 졸업작품 "Story-Pot" 조입니다



> KoBART (NLP Summarize)

***

BART(Bidirectional and Auto-Regressive Transformers)는 입력 텍스트 일부에 노이즈를 추가하여 이를 다시 원문으로 복구하는 autoencoder의 형태로 학습이 됩니다. 한국어 BART(이하 KoBART) 는 논문에서 사용된 Text Infilling 노이즈 함수를 사용하여 40GB 이상의 한국어 텍스트에 대해서 학습한 한국어 encoder-decoder 언어 모델입니다

저희는 이중 KoBART의 5개 기능중 Summarization 기능을 사용하여 저희의 입력받은 텍스트들을 요약할 예정입니다.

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

