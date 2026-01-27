# Flexible Thinking for Multimodal Emotional Support Conversation via Reinforcement Learning

*Fanfan Wang, Xiangqing Shen, Jianfei Yu\*, and Rui Xia\**

[![Conference](https://img.shields.io/badge/Paper-EMNLP_2025_Findings-D93B2E)](https://aclanthology.org/2025.findings-emnlp.70/)

Emotional Support Conversation (ESC) systems aim to alleviate user distress. However,  current Chain-of-Thought based ESC methods often employ rigid, text-only reasoning,  limiting adaptability in dynamic, multimodal  interactions and introducing reasoning noise  that degrades support quality. To address this,  we introduce "Flexible Thinking" for multimodal ESC, enabling models to adaptively select contextually relevant thinking aspects: Visual Scene, Emotion, Situation, and Response  Strategy. We first construct training data by  manually curating flexible thinking demonstrations on the MESC dataset, then using a Multimodal Large Language Model to synthesize  these processes for the full training set. Then,  we propose FIRES, a framework integrating Supervised Fine-Tuning (SFT) for initial learning  with Reinforcement Learning for refinement.  This two-stage approach helps FIRES transcend  SFT’s generalization limits and, crucially, directly links thinking processes to response quality via tailored rewards, moving beyond imitating potentially imperfect synthetic data. Experiments on MESC and EMOTyDA datasets  demonstrate FIRES’s effectiveness and generalizability in fostering higher-quality emotional  support responses through adaptive reasoning.


## 🛠️ Installation

## 📂 Data Preparation

Based on the timestamps provided by the [MESC](https://github.com/chuyq/MESC) dataset, we extract video clips from raw episodes of *In Treatment* via FFmpeg. We concatenate consecutive utterances from the same speaker to consolidate their conversational turns, and designate each therapist's turn as the target response for a instance, with preceding utterances serving as the conversation history.

The processed data files for training and inference are located in the `⁠data/` folder. 

Specifically, we extract the video clips using the following [FFmpeg](https://trac.ffmpeg.org/wiki/FilteringGuide#Escapingcharacters) command: `ffmpeg -i {video_file} -vf select='eq(pict_type\,I)' -vsync vfr -f image2 frame_%d.png`

## 🏋️ Training & Evaluation  
- Backbone: [Qwen2.5-VL-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-VL-7B-Instruct)

## 📝 Citation

If you find this repo useful in your research, please consider citing:
```
@inproceedings{wang2025flexible,
  title={Flexible Thinking for Multimodal Emotional Support Conversation via Reinforcement Learning},
  author={Wang, Fanfan and Shen, Xiangqing and Yu, Jianfei and Xia, Rui},
  booktitle={Findings of the Association for Computational Linguistics: EMNLP 2025},
  pages={1341--1356},
  year={2025}
}
```

## 🙏 Acknowledgement

Our implementation benefits from [ms-swift](https://github.com/modelscope/ms-swift), [LlamaFactory](https://github.com/hiyouga/LlamaFactory), [ESC](https://github.com/thu-coai/Emotional-Support-Conversation), [bert_score](https://github.com/Tiiiger/bert_score) and [EmpGPT-3](https://github.com/passing2961/EmpGPT-3). We appreciate their valuable contributions.
