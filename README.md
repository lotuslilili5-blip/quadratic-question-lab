# Quadratic Question Lab

An interactive maths tutor that starts from a student's own question about
quadratic functions: lock in a prediction, drag the parameters, compare
before and after, then get an explanation matched to the exact misconception.

**Live demo:** https://lotuslilili5-blip.github.io/quadratic-question-lab/
**Two-minute review path:** https://lotuslilili5-blip.github.io/quadratic-question-lab/?review=1

## How it works

1. **Pick a question** — start from a common confusion about
   `y = ax² + bx + c`, e.g. what the parameter `b` does to the graph.
2. **Lock in a prediction** — commit to an answer before seeing the result,
   so the misconception surfaces instead of staying hidden.
3. **Drag the parameters** — move `a`, `b`, and `c` and watch the parabola
   respond in real time, with a before/after comparison.
4. **Read the matched explanation** — the feedback targets the specific
   misconception behind the prediction, not a generic textbook paragraph.
5. **Practise** — 14 adaptive exercises, followed by a learning-card summary
   of what changed in your understanding.

Key actions in the interface are bilingual (Chinese / English).

## Run it locally

No build step and no dependencies — it is a single static page:

```bash
git clone https://github.com/lotuslilili5-blip/quadratic-question-lab.git
cd quadratic-question-lab
# open index.html in a browser, or serve it:
python3 -m http.server 8000
```

## Status

Actively maintained by its primary maintainer. Entered in Merry Shipmas
(December 2026) as an open build project, where it is going through peer
review; feedback from reviewers is folded back into the lesson flow.

## License

MIT — see [LICENSE](LICENSE).
