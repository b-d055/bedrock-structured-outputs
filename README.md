# Your JSON Schema Is a Prompt: AWS Bedrock Structured Output Examples

Companion notebook for the blog post: [**Your JSON Schema Is a Prompt**](https://dev.to/aws-builders/your-json-schema-is-a-prompt-tips-for-aws-bedrock-structured-output-5aie) by Bryan Doss.

Runnable examples demonstrating how schema design choices — field names, descriptions, ordering, and enums — directly affect the quality of structured LLM outputs on AWS Bedrock.

## Setup

### 1. Bedrock API Key

Generate an [Amazon Bedrock API key](https://docs.aws.amazon.com/bedrock/latest/userguide/api-keys.html):

1. Open the [Amazon Bedrock console](https://console.aws.amazon.com/bedrock/)
2. Select **API keys** in the left sidebar
3. Under **Long-term API keys**, click **Generate long-term API keys**
4. Copy the key immediately — it's only shown once

Set it in your environment:

```bash
export AWS_BEARER_TOKEN_BEDROCK="your-api-key"
```

### 2. Install Dependencies

```bash
python -m venv venv
source venv/bin/activate
pip install boto3
```

### 3. Run the Notebook

```bash
jupyter notebook bedrock-structured-output-schema-tips.ipynb
```

## What's Covered

| Tip | Concept | Example |
|-----|---------|---------|
| 0 | Basic structured output | Sentiment analysis |
| 1 | Field names are implicit instructions | Cryptic vs descriptive field names |
| 2 | Descriptions are micro-prompts | Support ticket extraction with business logic |
| 3 | Field order controls reasoning quality | Fraud detection with reasoning-first schema |
| 4 | Enums do two jobs at once | Structured code review |
| 5 | Handle missing data with nullable types | Contact extraction with partial info |
| All | Putting it all together | Job posting extractor |

## Resources

- [AWS Bedrock Structured Output Docs](https://docs.aws.amazon.com/bedrock/latest/userguide/structured-output.html)
- [AWS Blog: Structured Outputs on Bedrock](https://aws.amazon.com/blogs/machine-learning/structured-outputs-on-amazon-bedrock-schema-compliant-ai-responses/)
- [Dylan Castillo: Field ordering matters](https://dylancastillo.co/posts/llm-pydantic-order-matters.html)
- [PARSE: Schema optimization for extraction](https://arxiv.org/abs/2510.08623)
- [Instructor library](https://jxnl.github.io/instructor/concepts/prompting/)
