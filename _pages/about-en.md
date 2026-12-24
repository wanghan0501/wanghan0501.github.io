---
permalink: /en/
title: ""
excerpt: ""
author_profile: true
redirect_from:
  - /about-en/
  - /about-en.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='aboutme'></span>

I received my Bachelor's, Master's, and Ph.D. degrees from Sichuan University under the supervision of Professor Yi Zhang (IEEE Fellow and Founding Fellow of the Chinese Association for Artificial Intelligence) in the College of Computer Science. Currently, I am a postdoctoral fellow at Peking University School of Pharmacy, working with Prof. Zhenming Liu (Changjiang Scholar). Including co-authored papers, I have published 10+ academic papers <a href='https://scholar.google.com/citations?hl=en&user=LcrqNBsAAAAJ&view_op=list_works&sortby=pubdate'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=Citations"></a> and been granted 10+ national invention patents in China.

**Using AI to diagnose disease, and to design drugs.** From reading a medical image to designing a molecule: algorithms should serve life.

- 🏥 **Clinical deployment**: During my Ph.D. under Prof. Yi Zhang, as a core member of the West China Hospital–Sichuan University medical-engineering interdisciplinary team, I led the development of a full-cycle intelligent diagnosis and treatment system for colorectal cancer (assisted diagnosis / treatment / prognosis), trialed at West China Hospital of Sichuan University, Dazhou Central Hospital, and other institutions
- 💊 **Industrial validation**: At StoneWise, I led the development of 3D molecular generation models based on protein target structures, commercially validated by Roche and Kelun Pharmaceutical
- 🔬 **Ongoing**: Postdoctoral fellow at Peking University School of Pharmacy, working with Prof. Zhenming Liu, focusing on 3D molecule generation in protein pockets — making drug design a computable problem

<span class='anchor' id='-educations'></span>

# 🎓 Education
- *2025.04 -*, <a href="https://www.bjmu.edu.cn/"><img class="svg" src="/images/PKU_logo.svg" width="20pt"></a> Peking University, School of Pharmacy, Beijing, Postdoctoral Fellow
- *2019.09 - 2022.12*, <a href="https://www.scu.edu.cn/"><img class="svg" src="/images/SCU_logo.svg" width="20pt"></a> Sichuan University, College of Computer Science, Chengdu, Ph.D.
- *2018.09 - 2019.06*, <a href="https://www.scu.edu.cn/"><img class="svg" src="/images/SCU_logo.svg" width="20pt"></a> Sichuan University, College of Computer Science, Chengdu, M.S.
- *2014.09 - 2018.06*, <a href="https://www.scu.edu.cn/"><img class="svg" src="/images/SCU_logo.svg" width="20pt"></a> Sichuan University, College of Software & Wu Yuzhang Honors College, Chengdu, B.S.

<span class='anchor' id='-publications'></span>

# 📝 Publications & Patents

## 📜 Papers
---
- Jun Zhou<sup>#</sup>, Pilei Si<sup>#</sup>, Yan Zhang<sup>#</sup>, Jianqiong Song<sup>#</sup>, Tao He<sup>#</sup>, Qin Liu, Shaoqi Chen, Mengjie Tu, `Han Wang`, Qiang Guo, Xiaofeng Qi, Danli Zhang, Qi Zhang, Tingting Zhang, Linlin Pan, Shilin Li, Zhengzhong Tang, Julie Guo, Haitao Lan, Xue Li, Yan Tang, Min Tang, Qingyang Shen, Haiying Luo, Zhongbing Lang, Xiangqian Hu, Hui Du, Rongmei Tian, Xiaoxue Yang, Xiaoqin Gan, Fang Chen, Xuebin Liu, Wenqin Zhang, Qianrong Xie, Jie Zhang, Hang Yang, Xue Yang, Yuanli Kang, Minghao Xiong, Yuwei Zhang, Hengyan Liu, Meihua Wan, Yu Xiong, Tianhui Li, Chian Zhao, Hong Zhao<sup>\*</sup>, Xinwu Cui<sup>\*</sup>, Zhang Yi<sup>\*</sup>, Fanxin Zeng<sup>\*</sup>. A non-invasive end-to-end intelligent assistance system for breast ultrasound imaging. **Nature Communications**, 2026, 17:7301. [[Link]](https://www.nature.com/articles/s41467-026-73170-5)

- Fan Fan<sup>#</sup>, Bin Xi<sup>#</sup>, Xianghu Meng<sup>#</sup>, `Han Wang`<sup>#</sup>, Bowen Zhang, Qingbo Xu, Wei Feng, Wenfeng Gao, Xiaoman Wang, Yuji Wang, Hongbo Zhang<sup>\*</sup>, Feng Zhou<sup>\*</sup>, Zhenming Liu<sup>\*</sup>, Wenbiao Zhou<sup>\*</sup>, Bo Huang<sup>\*</sup>. Assessing conformation validity and rationality of deep learning-generated 3D molecules. **Nature Communications**, 2026, 17:2481. [[Link]](https://doi.org/10.1038/s41467-026-69303-5)

- Wei Feng<sup>#</sup>, Lvwei Wang<sup>#</sup>, Zaiyun Lin<sup>#</sup>, Yanhao Zhu<sup>#</sup>, `Han Wang`, ianqiang Dong, Rong Bai, Huting Wang, Jielong Zhou, Wei Peng, Bo Huang<sup>\*</sup>, Wenbiao Zhou<sup>\*</sup>. Generation of 3D molecules in pockets via a language model. **Nature Machine Intelligence**, 2024, 6(1): 62-73. [[Link]](https://doi.org/10.1038/s42256-023-00775-6)

- `Han Wang`<sup>#</sup>, Dan Jiang<sup>#</sup>, Haixian Zhang, Yujue Wang, Li Yang<sup>\*</sup>, David J Kerr<sup>\*</sup>, Zhang, Yi<sup>\*</sup>. An explainable coarse-to-fine survival analysis method on multi-center whole slide images. **IEEE Transactions on Artificial Intelligence**, 2023, 5(3): 1316-1327. [[Link]](https://doi.org/10.1109/TAI.2023.3285855)

- `Han Wang`<sup>#</sup>, Fasheng Yi<sup>#</sup>, Jingling Wang, Zhang Yi, Haixian Zhang<sup>\*</sup>. RECISTSup: Weakly-supervised Lesion Volume Segmentation using RECIST Measurement. **IEEE Transactions on Medical Imaging**, 2022, 41(7), 1849-1861. [[Link]](https://doi.org/10.1109/TMI.2022.3149168)

- `Han Wang`<sup>#</sup>, Hao Huang, Jingling Wang, Mingtian Wei, Zhang Yi, Ziqiang Wang<sup>\*</sup>, Haixian Zhang<sup>\*</sup>. An intelligent system of pelvic lymph node detection. **International Journal of Intelligent Systems**, 2021, 36(8), 4088-4116. [[Link]](https://doi.org/10.1002/int.22452)

- `Han Wang`<sup>#</sup>, Haixian Zhang, Junjie Hu, Ying Song, Sen Bai<sup>\*</sup>, Zhang Yi<sup>\*</sup>. DeepEC: An error correction framework for dose prediction and organ segmentation using deep neural networks. **International Journal of Intelligent Systems**, 2020, 35(12), 1987-2008. [[Link]](https://doi.org/10.1002/int.22280)

- `Han Wang`<sup>#</sup>, Junjie Hu, Ying Song, Lei Zhang, Sen Bai<sup>\*</sup>, Zhang Yi<sup>\*</sup>. Multi-view fusion segmentation for brain glioma on CT images. **Applied Intelligence**, 2022, 52(7), 7890-7904. [[Link]](https://doi.org/10.1007/s10489-021-02784-7)

## 🧪 Preprints
---
- `Han Wang`<sup>#</sup>, Dehua Lu<sup>#,\*</sup>, Weiping Lyu<sup>#</sup>, Siyu Xiu<sup>#</sup>, Cheng Shi<sup>#</sup>, Xiaonan Zhou, Bin Xi, Wei Feng, Yang Xiao, Yanming Chen, Haixian Zhang, Qi Li, Bo Huang<sup>\*</sup>, Zhenming Liu<sup>\*</sup>. A closed-loop reinforcement learning framework for rapid compound directed optimization. **bioRxiv**, 2026. [[Link]](https://doi.org/10.64898/2026.08.24.745890)

- `Han Wang`<sup>#</sup>, Guanglong Sun<sup>#</sup>, Bowen Zhang<sup>#</sup>, Yang Wang<sup>#</sup>, Bin Xi<sup>#</sup>, Minjian Yang, Chuanyu Liu, Yuyang Ge, Fan Fan, Wei Feng, Yanhao Zhu, Yang Xiao, Yuji Wang, Zhenming Liu<sup>\*</sup>, Daohua Jiang<sup>\*</sup>, Huting Wang<sup>\*</sup>, Wenbiao Zhou<sup>\*</sup>, Bo Huang<sup>\*</sup>. A unified language model bridging de novo and fragment-based 3D molecule design delivers potent CBL-B inhibitors for cancer treatment. **bioRxiv**, 2025. [[Link]](https://doi.org/10.1101/2025.11.13.688260)

- Bin Xi<sup>#</sup>, `Han Wang`<sup>#</sup>, Guanglong Sun<sup>#</sup>, Bowen Zhang<sup>#</sup>, Ruihan Mao, Yuyang Ge, Yang Wang, Jiangtao Zhang, Yiting Pan, Feng Zhou, Yuji Wang, Zhenming Liu, Daohua Jiang, Huting Wang, Wenbiao Zhou, Bo Huang<sup>\*</sup>. Pocket-based molecule generation with an SE(3)-equivariant language model leads to a potent and selective HPK1 inhibitor with *in vivo* efficacy. **bioRxiv**, 2025. [[Link]](https://doi.org/10.1101/2025.09.23.678079)

- Zheng Wang<sup>#</sup>, Tianyi Wang<sup>#</sup>, Haixian Zhang<sup>\*</sup>, Zhenyuan Huang, Chengxi Zhao, Changfu Li, Tiannan Liu, Ding Bai, Xianglong Han<sup>\*</sup>, Hang Zhao<sup>\*</sup>, `Han Wang`<sup>\*</sup>. An SE(3)-equivariant Crystal Structure Prediction Framework for Prospective Identification and Development of Bioactive Nucleoside Self-Assembling Materials. **bioRxiv**, 2026. [[Link]](https://doi.org/10.64898/2026.05.27.728070)

## 💡 Patents
---
- `Han Wang`, Wei Feng, Bo Huang, Wenbiao Zhou, Yang Xiao, Yanhao Zhu, ianqiang Dong. Training method for molecular prediction model and processing method for protein pocket: Beijing, CN118824355B[P]. 2025-02-14

- `Han Wang`, Dan Jiang, Yi Zhang, Li Yang, David J. Kerr, Xinyang Li, Haixian Zhang. Cancer prognosis survival prediction method, system, computer equipment and storage medium: Sichuan, CN115083574B[P]. 2022-12-06

- Zhenhua Tian<sup>#</sup>, `Han Wang`<sup>#</sup>, Heng Tao. Method and apparatus for constructing dataset for chemical structure recognition: Beijing, CN116721713B[P]. 2023-10-31

- Ling Liu, Yi Zhang, `Han Wang`, Sihan Chen. Epilepsy data statistics method and apparatus: Sichuan, CN109003680B[P]. 2021-04-09

- Yi Zhang, Ziqiang Wang<sup>#</sup>, `Han Wang`<sup>#</sup>, Mingtian Wei, Haixian Zhang, Wenjian Meng, Jingling Wang, Xuyang Yang, Junjie Cui, Shuo Huang, Yueyao Huang, Hao Huang, Zhen Pan. Lymph node detection method for medical images based on prior knowledge: Sichuan, CN112561912B[P]. 2021-06-01

- Yi Zhang, Ziqiang Wang, `Han Wang`, Hao Huang, Haixian Zhang, Mingtian Wei, Jingling Wang, Xiangbing Deng, Shuaihua Chen, Junjie Cui. Multi-level segmentation method for pelvis and its arterial blood vessels based on deep learning: Sichuan, CN112489047B[P]. 2021-06-01

- Yi Zhang, `Han Wang`, Tao He, Jianyong Wang, Yao Zhou, Yong Pi, Lei Zhang, Jixiang Guo. Breast ultrasound image grading method, device, equipment and storage medium: Sichuan, CN114219807B[P]. 2022-07-12

<span class='anchor' id='-funds'></span>

# 💰 Research Funding
- *2027.01-2029.12*, Young Scientists Fund of the National Natural Science Foundation of China (Class C), 300,000 CNY, `PI`.
- *2026.07*, Postdoctoral Fellowship Program (Grade C) of China Postdoctoral Science Foundation.
- *2026.01-2027.12*, China Postdoctoral Science Foundation (78th batch), 80,000 CNY, `PI`.
- *2021.04-2023.03*, Sichuan Science and Technology Innovation and Entrepreneurship Program, 80,000 CNY, `PI`.

<span class='anchor' id='-honors'></span>

# 🏅 Honors & Awards
- *2026.11*, 2026 iGEM Competition (Undergrad Section), **Gold Medal**, SCU-WestChina team, Sichuan University, `Instructor`, Paris, France
- *2026.10*, The 1st Collegiate Life Sciences Challenge (Western Region, Graduate Group), **Third Prize**, Track 1: AI for Macromolecule & Peptide Drug Design, Project: AI closed-loop design platform driving lymphatic vessel-targeted peptide development, `Instructor`, Sichuan University

<span class='anchor' id='-professions'></span>

# 💻 Work Experience
- *2023.01 - 2025.03*, StoneWise (Beijing) Technology Co., Ltd., Beijing
