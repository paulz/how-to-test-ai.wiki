Welcome to the how-to-test-ai wiki!

## Problem

LLM responses are not deterministic. How can we test our prompt in multiple user conversations.

1. To have a regression suite of tests, so future changes to prompt won't break existing functionality.
2. To enable iterations of prompt engineering to measure quality improvements.

## Attempted Solution

Use another LLM to verify responses from first LLM.

Use assertion prompt, like "does this response makes sense with this conversation. Only say YES or NO"