* SFT → Teach the model skills
* ICL → Show examples, hope it generalizes
* RAG → Give the model a memory
* RLHF → Teach preferences & values
* Multi-Agent → Let models think together

<html><head></head><body>
Dimension | SFT | ICL | RAG | RLHF | Multi-Agent
-- | -- | -- | -- | -- | --
Changes weights? | ✅ | ❌ | ❌ | ✅ | ❌
Needs labeled data | ✅ | ❌ | ❌ | ⚠️ (preferences) | ❌
Uses external knowledge | ❌ | ❌ | ✅ | ❌ | ⚠️
Runtime cost | Low | Medium | Medium–High | Low | High
Adaptability | Low | High | High | Medium | Very High
Alignment improvement | ⚠️ | ❌ | ❌ | ✅ | ⚠️
System complexity | Low | Low | Medium | High | Very High

</body></html>