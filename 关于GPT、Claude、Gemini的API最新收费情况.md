# API收费
## OpenAI：https://openai.com/api/pricing/
- **gpt-4o** Input: $5.00 / 1M  Output: $15.00 / 1M
- **gpt-4o mini** Input: $0.150 / 1M Output: $0.600 / 1M

## Claude：https://www.anthropic.com/pricing#anthropic-api
- **Claude 3.5 Sonnet** Input: $3 / 1M  Output: $15 / 1M
- **Claude 3 Opus** Input: $15 / 1M Output: $75 / 1M
- **Claude 3 Haiku** Input: $0.25 / 1M Output: $1.25 / 1M

## Gemini：https://ai.google.dev/pricing
- **Gemini 1.5 Pro** Input: $3.5(<128K) $7.0(>128K) / 1M  Output: $10.5(<128K) $21.0(>128K) / 1M
- **Gemini 1.5 Flash** Input: $0.075(<128K) $0.15(>128K) / 1M  Output: $0.3(<128K) $0.6(>128K) / 1M
- **Claude 3 Haiku** Input: $0.25 / 1M Output: $1.25 / 1M

# API限制
## Gemini：https://ai.google.dev/pricing
- **gemini免费限制：**
  - Flash：15 RPM (requests per minute) 1 million TPM (tokens per minute) 1,500 RPD (requests per day)
  - Pro：2 RPM (requests per minute) 32,000 TPM (tokens per minute) 50 RPD (requests per day)
- **gemini付费限制：**
  - Flash：1000 RPM (requests per minute) 4 million TPM (tokens per minute)
  - Pro：360 RPM (requests per minute) 4 million TPM (tokens per minute)

## Claude：https://docs.anthropic.com/zh-CN/api/rate-limits
- **Claude免费限制：**

模型层级 | 每分钟请求数 (RPM) | 每分钟令牌数 (TPM) | 每天令牌数 (TPD)
-- | -- | -- | --
Claude 3.5 Sonnet | 5 | 20,000 | 300,000
Claude 3 Opus | 5 | 10,000 | 300,000
Claude 3 Sonnet | 5 | 20,000 | 300,000
Claude 3 Haiku | 5 | 25,000 | 300,000

- **Claude 付费等级1（5美元）：**

模型层级 | 每分钟请求数 (RPM) | 每分钟令牌数 (TPM) | 每天令牌数 (TPD)
-- | -- | -- | --
Claude 3.5 Sonnet | 50 | 40,000 | 1,000,000
Claude 3 Opus | 50 | 20,000 | 1,000,000
Claude 3 Sonnet | 50 | 40,000 | 1,000,000
Claude 3 Haiku | 50 | 50,000 | 5,000,000

- **Claude 付费等级2（40美元）：**

模型层级 | 每分钟请求数 (RPM) | 每分钟令牌数 (TPM) | 每天令牌数 (TPD)
-- | -- | -- | --
Claude 3.5 Sonnet | 1,000 | 80,000 | 2,500,000
Claude 3 Opus | 1,000 | 40,000 | 2,500,000
Claude 3 Sonnet | 1,000 | 80,000 | 2,500,000
Claude 3 Haiku | 1,000 | 100,000 | 25,000,000

## OpenAI：https://platform.openai.com/settings/organization/limits

- **OpenAI免费限制：**

Model | Token limits | Request and other limits | Batch queue limits
-- | -- | -- | --
gpt-4o | 10,000 TPM | 3 RPM200 RPD | 90,000 TPD
gpt-4o-mini | 60,000 TPM | 3 RPM200 RPD | 200,000 TPD



