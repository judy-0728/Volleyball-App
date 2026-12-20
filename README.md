# Volleyball-App

We are maintaining this repo with code on daily basis.



### Phase 1 — Foundation (Sessions 1–3)
Learn the core Python tools every AI project uses. No deep math required — focus on reading, manipulating, and visualising data.

**Skills unlocked:** Load data, clean it, explore it, plot it, run a basic ML model.

---

### Phase 2 — Core AI (Sessions 4–5)
Learn to use pre-built AI models through Hugging Face and APIs. Build your first chatbot UI.

**Skills unlocked:** Use LLMs via APIs, build interactive apps with Streamlit.

---

### Phase 3 — AI for Images (Sessions 6–9)
Understand how AI works with images — from basic processing to generating new ones.

**Skills unlocked:** Process images, use CNNs, generate images, combine text + image AI.

---

### Phase 4 — Project (Sessions 10–14)
Apply everything to build, document, and present your own AI project.

**Skills unlocked:** Research, design, implement, evaluate, and present a real AI application.

---

## Final Deliverables Checklist

- [ ] Codebase submitted (clean, commented, runnable)
- [ ] Project report (sections: motivation → future work)
- [ ] Slideshow presentation (same sections as report)
- [ ] Demo video (walk through slides + live code demo)


### Sections in presentation and report: 
1. motivation 
2. problem statement identified and trying to solve
3. previous solutions already present in the Internet 
4. what are the gaps and challenges in previous solutions that my approach need to solve 
5. what is my proposed solution
6. how does it work 
7. experimental results 
8. advantages of my work 
9. limitations of my work 
10. future work 

1. We need to accept that the pre-trained model might be trained on something different than what we are expecting
2. The model generates a response depending on its confidence score
-With this confidence score we can ask to recheck with the user or produce a result
3. Once it gets the initial action wrong it starts getting the rest inccorect so it is best to break it into smaller intervels that it checks along the way.
4. For similar actions buckets (ex. rugby ball vs football) the model might get confused and they are the ones that need classification the most.