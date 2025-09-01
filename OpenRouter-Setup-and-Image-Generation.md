# OpenRouter Setup and Image Generation (Gemini 2.5 Flash Image Preview)

> This guide will help you:
> 1) Obtain and bind OpenRouter API Key to AionUi;
> 2) Enable the free Gemini 2.5 Flash Image Preview model in the image generation tool to achieve free-scheduling image generation capabilities.

**[English](OpenRouter-Setup-and-Image-Generation)** | [简体中文](OpenRouter接入与生图配置)

---

## Step 1: Get OpenRouter API Key

1. Visit `https://openrouter.ai/` and register/login using Google, GitHub, or email.
2. Open the Keys page: `https://openrouter.ai/keys`.
3. Click "Create Key", name your key (e.g., "AionUi"), and copy and save the generated key (only displayed once).

Note: Please keep your API Key secure and do not share it publicly.

![Create API Key Example](assets/Images/open%20router%20create%20key.jpeg)

---

## Step 2: Bind OpenRouter in AionUi

1. Open AionUi → Settings → Model Settings.
2. Add new model, select "OpenRouter" as the platform.
3. Paste the API Key copied from the previous step into the key input field and save.
4. After saving, AionUi will automatically verify the key's validity.

![Configure Large Model Example](assets/Images/configure%20llm.png)

---

## Step 3: Configure Free Image Generation Model (Gemini 2.5 Flash Image Preview)

1. Confirm that "Step 2: Bind OpenRouter" has been completed.
2. **Auto-configuration**: The current version of AionUi will automatically detect if you have configured OpenRouter. If configured, the system will automatically select `google/gemini-2.5-flash-image-preview:free` and enable the image generation tool.
3. **Manual configuration** (optional): If manual adjustment is needed, open AionUi → Settings → Tools Setting → Image Generation, and select at the model selection:
   - Recommended choice: `google/gemini-2.5-flash-image-preview:free`
   - If other models are needed, choose Gemini 2.5 Flash variants with image/image preview capabilities marked as free.
4. After configuration, AionUi will freely schedule the image generation tool to call this model based on conversation intent.

![Set Tool Large Model Example](assets/Images/set%20tool%20llm.png)

---

## Step 4: Verify Successful Configuration

- Return to chat and select a model that supports tool calls (such as Gemini 2.5 pro) to start a new session.
- Input "What tools do you have?" and you should see a tool list containing `image-generation`.
  ![Tool List Example](assets/Images/tool%20check.png)
- Try sending a simple image generation command, such as: "Generate a 1024×1024 blue neon cyberpunk city night view" to verify.
  ![Image Generation Test Example](assets/Images/image%20generation%20test.png)

---

## Step 5: Common Issues

- Can't see free models?
  - Open `https://openrouter.ai/models` and search for Gemini 2.5 Flash Image/Image Preview, select entries marked as free.
- Rate limiting or quota issues?
  - Request frequency limit: Maximum 20 requests per minute.
  - Daily request limit:
    - Users with less than $10 in purchased credits: Maximum 50 free model requests per day.
    - Users with $10 or more in purchased credits: Daily limit increases to 1000 requests.
  - If rate limiting is triggered, try again later or switch to other free/paid models.
- Security recommendations
  - Regularly rotate keys at `https://openrouter.ai/keys`; do not commit keys to public repositories.

---

References:
- OpenRouter official website and Keys page: `https://openrouter.ai/` `https://openrouter.ai/keys`
- Model list: `https://openrouter.ai/models`
- Discussion post: `https://linux.do/t/topic/919350`
