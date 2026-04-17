<!-- @format -->

# nlp-llm-multiclass-text-classification-endpoint-in-sagemaker

# Project description

- ## [PROJECT-LINK](https://github.com/hamzazahidulislam/LLM_course)

![Train-Build-with-AWS-SageMaker](./Train-Build-with-AWS-SageMaker.png)

## Cost 40-45$ When you train your project, it will cost almost 20-30$ and when you test your MODEL, it will occur 10-15$. You have to keep in mind.

## First train the mode. then test the model. Finally deploy the model

### Invoke API

`POST /api/invoke`

Request body:

`{
  "query": {
    "headline": "NASA develops new spaceships"
  }
}`

### Response

`["{\"predicted_label\": \"Science\", \"probabilities\": [[7.182412082329392e-05, 0.9996645450592041, 0.000205006348551251, 5.858638178324327e-05]]]", "application/json"]`
