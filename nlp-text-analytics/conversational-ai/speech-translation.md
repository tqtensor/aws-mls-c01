# Speech Recognition & Translation

## Amazon Transcribe

Amazon Transcribe is a managed ASR (Automatic Speech Recognition) service for converting speech to text.

### Key Features
- Supports multiple languages and real-time or batch transcription
- **Custom Vocabulary**: Upload a list of domain-specific terms (e.g., product names, acronyms, unique spellings/pronunciations) to improve recognition accuracy
  - Format: plain text file, one term per line, can include phonetic pronunciations
  - Updates are immediate—no retraining required
- **Custom Language Models**: Train with domain-specific data (e.g., sports commentary) to improve context and terminology recognition
  - Requires a dataset of transcribed audio (minimum data requirements apply)
  - Supports tuning for context, not just individual words

### Implementation Example
```python
import boto3
transcribe = boto3.client('transcribe')
transcribe.start_transcription_job(
    TranscriptionJobName='job-name',
    Media={'MediaFileUri': 's3://bucket/audio.mp3'},
    LanguageCode='es-ES',
    Settings={
        'VocabularyName': 'custom-vocab',
        'LanguageModelName': 'custom-language-model'
    }
)
```

## Amazon Translate

Amazon Translate is a managed neural machine translation service.

### Key Features
- Used to translate text output from Transcribe into target languages (e.g., Spanish to English, English to French/Spanish)
- Supports real-time and batch translation

### Integration Example
```python
translate = boto3.client('translate')
response = translate.translate_text(
    Text='Texto en español',
    SourceLanguageCode='es',
    TargetLanguageCode='en'
)
print(response['TranslatedText'])
```

## Amazon Comprehend

Amazon Comprehend is a managed NLP service for text analytics.

### Key Features
- **Sentiment Analysis**: Detects positive, negative, neutral, or mixed sentiment in text
- **Entity/Key Phrase Detection**: Extracts entities, key phrases, and topics from text
- **Use Case**: Run on translated text for sentiment analysis when original audio is in a non-English language

## Contact Lens for Amazon Connect

Contact Lens for Amazon Connect is a fully managed analytics solution for contact center calls.

### Key Features
- Provides call transcription, sentiment analysis (per line), issue detection, and categorization out-of-the-box
- Minimal configuration, no custom model training required
- Supports multi-language transcription and analytics
- **Best for**: End-to-end call analytics with the least operational overhead
- **Requirement**: Must use Amazon Connect as your telephony platform

## Implementation Patterns

### Multilingual Sentiment Analysis Pipeline
1. Use Amazon Transcribe to convert audio (any language) to text
2. Use Amazon Translate to convert text to English (if needed)
3. Use Amazon Comprehend for sentiment analysis

### Live Captioning with Domain-Specific Terms
1. Use Amazon Transcribe with a custom language model for context-aware transcription
2. Use Amazon Translate for real-time translation to target languages

## Customization & Tuning

### Custom Vocabulary
- Fastest way to improve recognition of specific words
- Can be updated frequently and by multiple users
- Immediate effect, no retraining

### Custom Language Model
- Needed for broader context/domain adaptation (e.g., sports, medical)
- Requires more data and setup
- Requires retraining for updates, not suitable for rapid/frequent changes

## Common Use Cases
- Sentiment analysis of foreign language audio from social media: Transcribe → Translate → Comprehend
- Improving ASR for product names in voicemail: Transcribe with custom vocabulary (phonetic spelling), manual updates as needed
- Live sports broadcast subtitles: Transcribe with custom language model → Translate
- Call center analytics: Contact Lens for Amazon Connect for transcription, categorization, issue detection, and sentiment

## Exam-Critical Points

### Transcribe: Custom Vocabulary vs. Custom Language Model

#### Custom Vocabulary
- For specific words/phrases (e.g., product names, acronyms)
- Use when you need to add or correct recognition of a limited set of terms
- Can be updated instantly, no retraining

#### Custom Language Model
- For broader domain adaptation (e.g., sports, medical, legal)
- Use when context and terminology are complex and go beyond individual words
- Requires more data and retraining for updates

### When to Use Contact Lens for Amazon Connect
- Use when you need end-to-end call analytics (transcription, sentiment, issue detection, categorization) with minimal setup and no custom model training
- Only available if using Amazon Connect as your telephony platform

### Service Selection Decision Tree
- **Audio in foreign language, need sentiment in English**: Transcribe (audio→text) → Translate (text→English) → Comprehend (sentiment)
- **Frequent updates to recognized terms needed**: Use Transcribe with custom vocabulary
- **Need context/domain adaptation for transcription**: Use Transcribe with custom language model
- **Call center analytics, minimal custom work**: Use Contact Lens for Amazon Connect

### Common Misconceptions & Gotchas
- *Custom Vocabulary* does NOT adapt to context or grammar—only improves recognition of listed words
- *Custom Language Model* is required for context/domain adaptation, but is more complex to manage
- *Contact Lens* is only available with Amazon Connect, not with third-party/legacy telephony platforms
- *Amazon Lex* is for conversational bots, not for general ASR customization
- *SageMaker* models (Seq2Seq, NTM, BlazingText) are for custom ML workflows, not for managed speech/text analytics

### Technical Details & Parameters

#### Transcribe Custom Vocabulary
- File format: .txt, max 50KB, up to 5,000 entries
- Can include IPA or custom phonetic notation

#### Transcribe Custom Language Model
- Requires at least 10,000 minutes of audio and corresponding transcripts for training
- Used for domain-specific adaptation

#### Translate
- Supports 70+ languages, real-time and batch

#### Comprehend
- Sentiment analysis supports multiple languages, but English is most robust
- Can analyze sentiment at document or sentence level

### Best Practices
- Always use custom vocabulary for rapid, frequent updates to recognized terms
- Use custom language models for complex, domain-specific transcription needs
- For live translation/subtitling, chain Transcribe (with custom language model if needed) and Translate
- For call analytics, prefer Contact Lens if using Amazon Connect

### Sample Exam Patterns
- If the scenario requires minimal operational overhead and managed analytics: Contact Lens
- If the scenario requires frequent updates by multiple users: Custom Vocabulary
- If the scenario requires domain-specific context: Custom Language Model
- If the scenario involves translation and sentiment: Transcribe → Translate → Comprehend

### Wrong Answer Patterns
- Avoid SageMaker-based solutions unless custom ML is explicitly required
- Lex is not for general ASR customization
- Custom language models are not suitable for rapid, frequent updates

## Summary Table

| Requirement                              | Service(s) & Feature(s)                | Notes                                      |
|-------------------------------------------|----------------------------------------|--------------------------------------------|
| Speech-to-text (multi-language)           | Amazon Transcribe                      | Use custom vocab/language model as needed  |
| Improve recognition of specific words     | Transcribe Custom Vocabulary           | Fast, frequent updates                     |
| Domain/context adaptation                 | Transcribe Custom Language Model       | Requires training data, retraining         |
| Translate text between languages          | Amazon Translate                       | Real-time or batch                         |
| Sentiment analysis on text                | Amazon Comprehend                      | Best on English                            |
| End-to-end call analytics                 | Contact Lens for Amazon Connect        | Minimal setup, only with Amazon Connect    |

## References
- [Amazon Transcribe Custom Vocabulary](https://docs.aws.amazon.com/transcribe/latest/dg/custom-vocabulary.html)
- [Amazon Transcribe Custom Language Models](https://docs.aws.amazon.com/transcribe/latest/dg/custom-language-models.html)
- [Amazon Translate](https://docs.aws.amazon.com/translate/latest/dg/what-is.html)
- [Amazon Comprehend](https://docs.aws.amazon.com/comprehend/latest/dg/what-is.html)
- [Contact Lens for Amazon Connect](https://docs.aws.amazon.com/connect/latest/adminguide/contact-lens.html)

---

**📝 Study Guidance:** Use this cheatsheet to guide your study, but always try to read the full documentation from AWS for comprehensive understanding.