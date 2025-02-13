# 1. 해결할 문제: feed 요약

ai api를 사용하여, feed를 120자 이내로 요약하여 홍보할 수 있는 텍스트 생성

# 1. 해결 과정

## api-tools summarization 사용

### 적용

clova studio의 api-tool 중 요약 모델을 바로 사용해보기로 했습니다.

api 에서 body로 보낼 수 있는 데이터는 아래와 같습니다.

![image (6)](https://github.com/user-attachments/assets/830217cb-e9ec-436f-80af-29343c78d939)

(참고 : https://clovastudio.ncloud.com/explorer/tools/summarizationv2/summarizationv2)

```tsx
		const API_KEY = '~~~';
    const URL =
      'https://clovastudio.stream.ntruss.com/testapp/v1/api-tools/summarization/v2';

    const callClovaLLM = async (feedData) => {
      try {
        const body = {
          texts: [
            "문서: 뒤의 문자열들을 홍보하는 요약 메세지를 120자 이내로로 작성해줘. 요약은 '~~에 대해서 설명하는 글입니다.' 형태로 하되 주어지는 문자열들은 XML 형태야. 문서:" +
              feedData,
          ],
          segMinSize: 300,
          includeAiFilters: true,
          autoSentenceSplitter: true,
          segCount: 2,
        };
        const response = await fetch(URL, {
          method: 'POST',
          headers: {
            Authorization: `Bearer ${API_KEY}`, // 발급받은 API 키를 입력
            'X-NCP-CLOVASTUDIO-REQUEST-ID': '~~~~', // 유일한 요청 ID
            'Content-Type': 'application/json',
          },
          body: JSON.stringify(body),
        });

```

### 결과

```json
{
  status: { code: '20000', message: 'OK' },
  result: {
    text: '- 뒤의 문자열들을 홍보하는 요약 메시지를 작성해달라고 함\n' +
      '- 앱을 만들 때 개발자들이 자주 고민하는 문제 중 하나는 어떤 앱 종류를 선택할지임\n' +
      '- 네이티브, 하이브리드, 웹앱은 각각의 특징이 달라서 목적에 맞는 선택이 필요함\n' +
      '- 네이티브 앱은 특정 운영체제(OS)에서만 실행되는 앱임\n' +
      '- 하이브리드 앱은 하나의 코드로 iOS와 Android 두 가지 플랫폼을 모두 지원하는 앱임\n' +
      '- HTML, CSS, JavaScript를 사용하여 앱을 개발하고 패키징함\n' +
      '- 웹과 네이티브의 장점을 결합한 앱은 웹과 네이티브의 장점을 결합한 앱임\n' +
      '- 웹앱은 웹사이트처럼 작동하는 앱임\n' +
      '- 사용자는 앱을 설치하는 대신 브라우저를 통해 웹앱에 접속하여 서비스를 이용함\n' +
      '- 앱의 종류를 선택하는 것은 중요한 결정임\n' +
      '- 프로젝트의 목적, 예산, 기능 요구 사항에 따라 가장 적합한 앱 종류를 선택해야 함',
    inputTokens: 2351,
    aiFilter: [ [Object], [Object], [Object] ]
  }
}
```

위 결과를 확인 후, 요청의 body-text 속성에 함께 포함해 두었던 결과 format이 적용되지 않음을 알 수 있었습니다.

⇒  요청의 body-text 속성엔 요약이 될 문서 내용만이 포함되어야 하며 프롬프트를 따로 지정할 수 없습니다.

## LLM Playground에서의 테스트 앱 적용

### 적용

prompt 데이터를 적용하기 위하여, HCX-003 모델의 LLM을 사용했습니다.

아래와 같이 요청의 body 속 messages의 role을 “system”으로 한 후, 해당 content에 prompt를 작성하면 프롬프트가 적용됩니다.

```tsx
 const callClovaLLM = async (feedData) => {
      try {
        const body = {
          messages: [
            {
              role: 'system',
              content: `- 당신은 텍스트 요약 어시스턴트입니다.
- 주어진 XML 형태의 텍스트를 분석하고 핵심 주제를 추출하여 120자 이하 요약을 제공합니다.
- 이 글에 대한 요약은 해당 글을 홍보하고자 하는 목적으로 사용되며, 내부 내용에 대한 상세한 부분은 요약에 포함되면 안됩니다.
- 답변 형태 : ~~~한 주제에 대해 다루고 있는 포스트입니다.`,
            },
            {
              role: 'assistant',
              content: feedData,
            },
          ],
          topP: 0.6,
          topK: 0,
          maxTokens: 256,
          temperature: 0.1,
          repeatPenalty: 2.0,
          stopBefore: [],
          includeAiFilters: true,
          seed: 0,
        };

				const response = await fetch(URL, {
          method: 'POST',
          headers,
          body: JSON.stringify(body),
        });

        if (!response.ok) {
          throw new Error(`HTTP error! status: ${response.status}`);
        }
				
				console.log(response.text());
				
        } catch (error) {
        console.error('에러 발생:', error);
      }
    };
```

그러나 결과값이 실시간 stream으로 응답이 오게 되어, 이를 병합하고 거르는 데이터 필터링이 필요함을 확인했습니다.

- 예시
    
    ![image (7)](https://github.com/user-attachments/assets/4f57a626-03a4-47b0-8ad7-f2a65d782cb5)
    

event 타입은 [”token”, “result”, “signal”] 세 가지로 이중 result 이벤트의 데이터만 가져올 수 있도록 했습니다.

```tsx

        const reader = response.body.getReader();
        const decoder = new TextDecoder('utf-8');
        let accumulatedText = '';

        while (true) {
          const { done, value } = await reader.read();

          if (done) break;

          const chunk = decoder.decode(value, { stream: true });
          const isResult = chunk.match(/event:result/g);
          if (!isResult) continue;
          const dataMatches = chunk.match(/data:\s*(\{.*?\})/g);

          if (dataMatches) {
            dataMatches.forEach((data) => {
              try {
                const jsonString = data.replace('data:', '').trim() + '}';
                const parsedData = JSON.parse(jsonString);
                if (parsedData.message?.content) {
                  accumulatedText += parsedData.message.content;
                }
              } catch (error) {
                console.error('JSON 파싱 실패:', error);
              }
            });
          }
        }
        console.log('응답 데이터:', accumulatedText);
      
    };
```

### 결과

![image (8)](https://github.com/user-attachments/assets/07913bcc-9c87-4fc4-a43c-abe79dae9c1b)

feed XML 데이터를 통해 50자 이내의 홍보 요약글이 작성됨을 확인 할 수 있었습니다.

# 2. 해결할 문제: 너무 잦은 요청으로 인한 오류

rss accept 를 통해 새로 갱신된 feed를 모두 요약 요청을 보내며, 글자 수 초과로 인해 재요청 시 아래와 같은 오류 발생했습니다.

![image (9)](https://github.com/user-attachments/assets/95723b92-5c32-490f-87c0-1d57467721d3)

이는 요청 빈도가 너무 빠르다는 뜻으로 api 요청을 지연시키거나, api key의 rate limit을 확인하여 더 높이는 방식 등이 있습니다.

# 2. 해결 과정

테스트용 api 키를 사용 중인 지금은 사양에 맞게 api 요청 지연 방식을 먼저 도입해보기로 했습니다.

```tsx
if (response.status === 429) {
          console.warn('Rate limit 초과. 재시도 중...');
          await delay(500);
          continue;
        }
```

더하여 최대한 재시도 요청을 줄일 수 있도록 요청 시 body 속성의 maxToken값을 120으로 감소시켰습니다.

![image (10)](https://github.com/user-attachments/assets/9c684e59-07ec-43dd-a9be-0f63831cca42)

# 3. 고민해본 부분: 응답 내용 필터링

![image (11)](https://github.com/user-attachments/assets/afb3bb3c-37b7-44bc-b9fc-8bafe7cf5b4d)

서비스 앱 신청에 대해 살펴보는 과정에서, ai 응답에 대해 욕설과 같은 비적절한 응답에 대해 처리하는 과정이 필요함을 확인했습니다.

# 3. 해결 과정

ai filter를 true로 해둔 상황이지만 실 사용 시 비속어를 포함하는 응답을 확인하기 위해 테스트를 해보고자 했습니다.

** AI Filter 기능은 CLOVA Studio를 통해 생성된 서비스 앱에서 욕설 등 부적절한 결과물이 출력되는 것을 감지하여 사용자에게 알려주는 기능입니다.

https://guide.ncloud-docs.com/docs/clovastudio-ethics

playground 내에서 비속어를 포함하는 문장을 입력해보았습니다.

![image (12)](https://github.com/user-attachments/assets/c4990894-049c-41b4-b2f5-305774be4e73)

위와 같이 응답에는 비속어가 응답에 포함되지 않음을 확인했습니다.

# 4. 해결할 문제: 입력 데이터의 제한량

입력 데이터가 제한량보다 큰 경우 응답이 반환되지 않는 문제 확인

![image (13)](https://github.com/user-attachments/assets/9c33cced-dd01-40b5-a42c-21377267ff6f)

![image (14)](https://github.com/user-attachments/assets/8fe549ed-7da8-434a-ba95-8f8b4d9b84e3)

참고 : https://guide.ncloud-docs.com/docs/clovastudio-info

위와 같이, HCX-003의 최대 입력 토큰은 7600 토큰.

# 4. 해결 과정

HCX-003 모델을 사용하고 있으며, 현재 출력 토큰의 maxToken 값을 120으로 지정해놓은 상태이기 때문에 최대 입력 토큰인 7600 토큰을 사용해도 문제가 발생하지 않을 것을 알 수 있었습니다.

7600 토큰을 한국어로 임의로 변경하여 약 7600자로 지정한 후, 입력 content 데이터가 이를 넘는 경우 뒤 쪽 데이터를 substring으로 잘라내어 사용했습니다.

![image (15)](https://github.com/user-attachments/assets/7b8dd50b-c60a-4180-899b-7fdfca95d2ae)

적용 후, 빈 응답 데이터가 오는 문제를 해결할 수 있었습니다.