# SnapInventory

Turn a photograph into a checked inventory list you can download. In this three-hour introductory lab for BS Artificial Intelligence at SEECS, NUST, you wire a pretrained object detector into a Python web app, test your code, and deploy it online.

**[Open the lab handout (`LAB.md`) →](LAB.md)**

Everything runs in your browser with GitHub Codespaces and deploys to Streamlit Community Cloud—no local setup, webcam, API key, or paid plan is required. The pretrained model and sample photos are included.

![SnapInventory detecting office equipment such as chairs, monitors, a keyboard, books, and a potted plant in the main sample photo.](docs/completed-example.png)

---

## Project submission

*Students: complete this section after deploying your app (see Section 7 of `LAB.md`). Answer the three questions in your own words (1–2 lines each) without using AI tools.*

- **Live app:** ** https://snapinventory-z7gvsc4yttb5vgsqxb4ibt.streamlit.app/*

### Confidence threshold experiment

1. **Using the `Office equipment` sample photo, choose two confidence settings that produce different inventory results. What settings did you choose, and how did the detected objects and their counts change?**
   *- At 0.20, more objects were detected because the system accepted predictions with lower confidence scores.
- At 0.35, fewer objects were detected because some predictions did not meet the higher threshold.
- At 0.70, no objects were detected because none of the predictions reached the required confidence level.*

2. **Which function you implemented controls this behaviour, and how does it decide which detections to keep?**
   *TODO 3 filtering function controls this behaviour.
- It receives the predictions and minimum confidence threshold.
- It checks the confidence score of each detected object.
- If the confidence score is greater than or equal to the threshold, the detection is kept.
- If the score is below the threshold, the detection is removed.
For example, if the threshold is 0.35:
- Confidence 0.46 → Kept.
- Confidence 0.39 → Kept.
- Confidence 0.21 → Removed.*

3. **In a real warehouse, store, or lab inventory system, what practical problem could happen if this threshold were set too low or too high?**
   *If the threshold is too low:
- The system may accept incorrect detections.
- It may count objects that are not actually present.
- This can result in inaccurate inventory records.
If the threshold is too high:
- The system may reject correctly detected objects.
- Some actual items may be missing from the inventory.
- This can result in undercounting.
  A suitable confidence threshold is important for maintaining accurate inventory records.Confidence filtering is important because the system needs to balance accepting correct predictions and avoiding incorrect ones.*
