# Hi, I'm Ayşegül

I'm an AI Engineer at ING in Istanbul. I build backend services for a platform where AI agents run banking workflows, and I work on how teams get controlled access to LLMs. Before that I spent about three years on messaging, email and document services, mostly in Java and Spring Boot.

I also give talks and write about testing AI applications and designing agent systems.

## Open source

- **LiteLLM**: I reported two bugs and co-authored both fixes.
  - The content filter skipped streamed `/v1/responses` output, so blocked words and email addresses reached the client ([#61673](https://github.com/BerriAI/litellm/issues/61673), fixed in [#61708](https://github.com/BerriAI/litellm/pull/61708)).
  - `/key/list` repeated some keys and skipped others when paging ([#61411](https://github.com/BerriAI/litellm/issues/61411), fixed in [#61507](https://github.com/BerriAI/litellm/pull/61507)).
- **LangChain4j**: one fix merged, another in review.
  - Ollama streaming calls waited forever when the response was cut off before the end, with no result and no error ([#7753](https://github.com/langchain4j/langchain4j/issues/7753), fixed in [#7754](https://github.com/langchain4j/langchain4j/pull/7754)).
  - In review: the JSON schema for a `List` or `Set` of recursive POJOs has references that cannot be resolved ([#7751](https://github.com/langchain4j/langchain4j/issues/7751), [#7752](https://github.com/langchain4j/langchain4j/pull/7752)).

## Talks

- **Testing the Untestable: How to Test AI Applications and What About Cost?** QEDx 2026, ING's Quality Engineering Day, Amsterdam, July 2026. The demo code is in [testing-agent-demo](https://github.com/ayseglaydgan/testing-agent-demo).
- **Agent'ları Production'a Hazırlamak — Enterprise Agentic Dönüşümde Bir Yıl** (in Turkish). Diva: Dive Into AI, Istanbul, May 2026.

## Writing (in Turkish)

- [Agentic Enterprise Mimarilerinde Orchestration Katmanı](https://medium.com/@ayseglaydgan/agentic-enterprise-mimarilerinde-orchestration-katman%C4%B1-28a11189a8b5)
- [Agent Sistemlerde Domain-Driven Design Rönesansı](https://medium.com/@ayseglaydgan/agent-sistemlerde-domain-driven-design-r%C3%B6nesans%C4%B1-5d47fca05dc6)
- [Kurumsal Sistemlerin Yeni İkilemi: Rule-Based'den AI Agent'lara Geçiş Rehberi](https://medium.com/@ayseglaydgan/kurumsal-sistemlerin-yeni-i%CC%87kilemi-rule-basedden-ai-agent-lara-ge%C3%A7i%C5%9F-rehberi-a9fd92d174fd)

## Contact

[LinkedIn](https://linkedin.com/in/ayseglaydogan/) · [Medium](https://medium.com/@ayseglaydgan) · [X](https://twitter.com/ayseglaydgan/) · aysegulaydoganoguz@gmail.com
