## Logging text best practice

1. Be as concise as possible
   - Try to eliminate unnecessary words
   - Keep removing until the stage where removing any remaining word will ruin the meaning
2. Keep logging to one line
3. Use lower case characters
4. Don't put a period at the end

## Log types

| Type    | Format                                |
| ------- | ------------------------------------- |
| Opening | `[hash] [id] [action_type] [payload]` |
| Info    | `[file_path] error_text`              |
| Closing | `[hash] [id] [action_type] [payload]` |