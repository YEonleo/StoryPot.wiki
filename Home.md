가천대학교 2022 3-1 졸업작품 "Story-Pot" 조입니다



> KoBART (NLP Summarize)

***

BART(Bidirectional and Auto-Regressive Transformers)는 입력 텍스트 일부에 노이즈를 추가하여 이를 다시 원문으로 복구하는 autoencoder의 형태로 학습이 됩니다. 한국어 BART(이하 KoBART) 는 논문에서 사용된 Text Infilling 노이즈 함수를 사용하여 40GB 이상의 한국어 텍스트에 대해서 학습한 한국어 encoder-decoder 언어 모델입니다

저희는 이중 KoBART의 5개 기능중 Summarization 기능을 사용하여 저희의 입력받은 텍스트들을 요약할 예정입니다.

아래는 저희가 KoBART Summarization에 임의의 뉴스를 요약한 예시입니다.


<img width="792" alt="스크린샷 2022-06-16 15 43 22" src="https://user-images.githubusercontent.com/90837906/174008440-946c8ef1-555c-4e79-b58c-fdc7c53bb8ff.png">
<img width="748" alt="스크린샷 2022-06-16 15 43 54" src="https://user-images.githubusercontent.com/90837906/174008459-c6547927-adf6-4de7-8b59-ac821d8d20c3.png">



Reference: https://github.com/SKT-AI/KoBART

> DALL-E (Draw)

***


DALL·E Flow는 Text Prompt 에서 고화질 이미지를 생성하기 위한 대화형 WorkFlow 입니다. 저희는 DALL-E Flow를 이용하여 저희가원하는 스토리보드의 컷씬을 생성해 낼것입니다.
