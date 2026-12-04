# Response Time Experiment - Local LLM Chatbot

## 1. Objective

Measure how long the chatbot application takes to send a question to Ollama and process the returned response. This is the application's overall request and response-processing time, not model generation time alone.

## 2. System Information

### Hardware

| Component | Information |
|---|---|
| RAM | 16 GB DDR5 |
| Memory speed | 4800 MT/s |
| Form factor | SODIMM |
| CPU | Not recorded |
| GPU | Not recorded |
| Laptop model | Not recorded |

### Software and model

- Python
- Streamlit
- Ollama
- Llama 3.2 1B
- Software version numbers: Not recorded

## 3. Measurement Method

The application starts its timer before sending the HTTP request to Ollama. It stops the timer after the HTTP response has been received and its JSON content has been parsed.

Therefore, the measurement includes the overall HTTP request and response-processing time, including response parsing. It can include Ollama processing and response-transfer time, so it does not measure model generation time alone.

## 4. Original Experimental Results

| Test | Question/topic | Response time |
|---|---|---:|
| 1 | Artificial Intelligence | 36.86 seconds |
| 2 | Python | 13.84 seconds |
| 3 | Machine Learning | 11.33 seconds |
| 4 | Cloud Computing | 11.06 seconds |
| 5 | Database | 12.56 seconds |

## 5. Original Five-Test Average

Average = total response time / number of original tests

Average = 85.65 seconds / 5

**Original five-test average = 17.13 seconds**

The additional Python test below is not included in this average.

## 6. Additional Test

This test was recorded after the original five tests and is reported separately.

| Test | Question | Response time | Result |
|---|---|---:|---|
| Additional test 1 | What is Python? | 14.66 seconds | An answer was generated using Ollama and Llama 3.2 1B. |

## 7. Test Conditions and Limitations

The following details were not recorded:

- Test dates and times.
- Whether the model was already loaded before each test.
- Whether the computer was idle or running other applications and workloads.
- The exact wording of the original five prompts; only their topics were recorded.
- CPU model, GPU model, and laptop model.
- Software version numbers.

Because these conditions were not recorded, the measurements should be treated as observations from the recorded tests, not as a controlled benchmark. The timings represent the application's overall HTTP request and response-processing time, not model-only generation time.

## 8. Observation and Conclusion

For the original five tests, the fastest response was 11.06 seconds and the slowest was 36.86 seconds. Their average was 17.13 seconds. The additional question, "What is Python?", took 14.66 seconds and is kept separate from the original average.
