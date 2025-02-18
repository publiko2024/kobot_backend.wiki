# FAQ

### Q1. Kobot의 주요 목표는 무엇인가요?
**A:** 장애인의 디지털 격차를 해소하고, 사용자에게 정확하고 빠른 정보를 제공하는 AI 기반 챗봇 서비스를 구현하는 것입니다.

### Q2. RAG란 무엇이며, 왜 도입했나요?
**A:** RAG(Retrieval-Augmented Generation)는 VectorDB에서 관련 정보를 검색하여 ChatModel에 함께 전달함으로써, 생성형 AI의 hallucination 현상을 방지하고 정확한 응답을 제공하기 위함입니다.

### Q3. 캐싱 전략을 통해 얻은 이점은 무엇인가요?
**A:** 캐싱 도입으로 평균 응답 시간을 94.33% 단축하고, OpenAI API 호출 비용을 23.3% 절감하는 등 성능과 비용 측면에서 큰 개선 효과를 얻었습니다.

### Q4. 문서 저장 시 발생한 문제는 어떻게 해결했나요?
**A:** TikaDocumentReader로 추출한 텍스트를 적절히 chunking하는 과정에서 발생한 Elasticsearch bulk 제한 문제를, sentence 단위로 나누고 StringBuilder를 활용하여 해결했습니다.
