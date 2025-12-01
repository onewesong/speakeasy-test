# Omniedge SDK

## Overview

OpenAI API: OpenAI Chat / Embedding / Image Generation API documentation (OAS3).

### Available Operations

* [post_chat_completions](#post_chat_completions) - Chat 生成接口（Chat Completions）
* [post_embeddings](#post_embeddings) - 嵌入向量生成（Embeddings）
* [post_images_generations](#post_images_generations) - 图像生成接口（Image Generation）

## post_chat_completions

使用 GPT 模型执行对话生成。

### Example Usage

<!-- UsageSnippet language="python" operationID="post_/chat/completions" method="post" path="/chat/completions" -->
```python
from omniedge import Omniedge
import os


with Omniedge(
    bearer_auth=os.getenv("OMNIEDGE_BEARER_AUTH", ""),
) as o_client:

    res = o_client.post_chat_completions(model="CTS", messages=[
        {},
    ], temperature=0.7, stream=False)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `model`                                                                                   | *str*                                                                                     | :heavy_check_mark:                                                                        | 模型名称，例如 gpt-4o、gpt-4o-mini                                                                |
| `messages`                                                                                | List[[models.ChatCompletionRequestMessage](../../models/chatcompletionrequestmessage.md)] | :heavy_check_mark:                                                                        | 会话消息列表                                                                                    |
| `temperature`                                                                             | *Optional[float]*                                                                         | :heavy_minus_sign:                                                                        | N/A                                                                                       |
| `max_tokens`                                                                              | *OptionalNullable[int]*                                                                   | :heavy_minus_sign:                                                                        | N/A                                                                                       |
| `stream`                                                                                  | *Optional[bool]*                                                                          | :heavy_minus_sign:                                                                        | N/A                                                                                       |
| `retries`                                                                                 | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                          | :heavy_minus_sign:                                                                        | Configuration to override the default retry behavior of the client.                       |

### Response

**[models.ChatCompletionResponse](../../models/chatcompletionresponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| errors.OmniedgeDefaultError | 4XX, 5XX                    | \*/\*                       |

## post_embeddings

将文本转换为向量表示。

### Example Usage

<!-- UsageSnippet language="python" operationID="post_/embeddings" method="post" path="/embeddings" -->
```python
from omniedge import Omniedge
import os


with Omniedge(
    bearer_auth=os.getenv("OMNIEDGE_BEARER_AUTH", ""),
) as o_client:

    res = o_client.post_embeddings()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `model`                                                             | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | 嵌入模型名称，如 text-embedding-3-small                                     |
| `input`                                                             | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | 输入文本                                                                |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.EmbeddingResponse](../../models/embeddingresponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| errors.OmniedgeDefaultError | 4XX, 5XX                    | \*/\*                       |

## post_images_generations

根据提示词生成图片。

### Example Usage

<!-- UsageSnippet language="python" operationID="post_/images/generations" method="post" path="/images/generations" -->
```python
from omniedge import Omniedge
import os


with Omniedge(
    bearer_auth=os.getenv("OMNIEDGE_BEARER_AUTH", ""),
) as o_client:

    res = o_client.post_images_generations(size="1024x1024")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `model`                                                             | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | 图像生成模型，如 gpt-image-1                                                |
| `prompt`                                                            | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | 图像生成提示词                                                             |
| `size`                                                              | [Optional[models.Size]](../../models/size.md)                       | :heavy_minus_sign:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.ImageGenerationResponse](../../models/imagegenerationresponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| errors.OmniedgeDefaultError | 4XX, 5XX                    | \*/\*                       |