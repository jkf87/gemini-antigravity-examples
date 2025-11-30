---
name: generate_youtube_titles
description: Generate YouTube title examples and a thumbnail from a topic or transcript file
---

1. Ask the user for the topic or the path to the transcript file.
2. If the user provides a file path:
    a. Verify the file exists.
    b. Read the content of the file.
3. If the user provides a topic, use it as the input context.
4. Generate 10 catchy, high-CTR YouTube title examples based on the input.
    - Include a variety of styles (e.g., "How-to", "Listicle", "Question", "Negative/Warning", "Storytelling").
    - Ensure the titles are optimized for the target audience implied by the content.
5. Present the list of generated titles to the user.
6. Ask the user to select the best title from the list.
7. Generate a detailed image generation prompt for a YouTube thumbnail based on the selected title and the original content.
    - The prompt MUST start with "YouTube thumbnail, 16:9 aspect ratio. " followed by the visual description.
    - It should describe a high-quality, eye-catching image.
    - It should include visual elements relevant to the title and topic.
    - It should specify a style (e.g., "photorealistic", "illustration", "minimalist") that fits the content.
    - The prompt MUST request the inclusion of the main keywords from the Korean title as text overlay on the image. Specify that the text should be in Korean, bold, and easy to read.
8. Use the `generate_image` tool to create the thumbnail using the generated prompt.
    - Set the `ImageName` to a snake_case version of the selected title (truncated if necessary).
9. Present the generated thumbnail to the user.
