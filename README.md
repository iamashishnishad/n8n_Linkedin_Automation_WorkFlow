# Automation Workflow

This repository contains the exported JSON configuration for our n8n automation workflow. 

## Overview
- `automation linkedin.json`: The n8n workflow export.

### LinkedIn Automation Workflow

This n8n automation streamlines the process of researching, generating, and publishing professional LinkedIn posts. The workflow follows these steps:

1. **Trigger**: Starts when a form is submitted containing a `Post Topic` and `Target Audience`.
2. **Research**: Uses **Tavily Search** (via HTTP request) to fetch the most up-to-date and accurate information about the topic.
3. **Content Generation**: Uses **Google Gemini** to draft a high-quality, engaging, and professional LinkedIn post tailored to the target audience based on the research.
4. **Image Prompt Generation**: Another Gemini agent analyzes the generated post to create an abstract and professional prompt for an accompanying image.
5. **Image Generation**: Sends the prompt to a **Hugging Face** model (`black-forest-labs/FLUX.1-schnell`) to generate a relevant, high-quality image.
6. **Publishing**: Finally, it automatically creates and publishes the post with the attached image directly to **LinkedIn**.

## Demo Video

You can watch the video below to see how the automation works:

[![LinkedIn Automation Workflow Demo](https://img.youtube.com/vi/cevmlVavBNI/0.jpg)](https://www.youtube.com/watch?v=cevmlVavBNI)

[Watch the demo on YouTube](https://www.youtube.com/watch?v=cevmlVavBNI)
