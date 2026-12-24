---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='aboutme'></span>

本硕博均毕业于四川大学，师从计算机学院章毅教授（IEEE Fellow、中国人工智能学会创始会士），现为北京大学药学院在站博士后，合作导师为刘振明研究员（长江学者）。包括合著，已经发表 10+ 篇学术论文
 <a href='https://scholar.google.com/citations?hl=zh-CN&user=LcrqNBsAAAAJ&view_op=list_works&sortby=pubdate'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=引用"></a>，申请并获授权 10+ 项国家发明专利。

**用 AI 看病，也用 AI 造药。** 从看懂一张影像，到设计一个分子：算法应当服务于生命。

- 🏥 **临床落地**：博士期间师从章毅教授，作为华西医院-四川大学医工交叉团队核心成员，主导构建结直肠癌全周期智能诊疗系统（辅助诊断/治疗/预后），已在华西医院、达州市中心医院等机构试用
- 💊 **工业验证**：在望石智慧主导开发基于蛋白靶标结构的三维分子生成模型，通过罗氏制药、科伦药业商业化验证
- 🔬 **现在进行时**：北京大学药学院博士后，合作导师刘振明研究员，聚焦蛋白口袋中的三维分子生成——让药物设计成为可计算的问题

<span class='anchor' id='-educations'></span>

# 🎓 教育经历
- *2025.04 -*, <a href="https://www.bjmu.edu.cn/"><img class="svg" src="/images/PKU_logo.svg" width="20pt"></a> 北京大学 药学院, 北京海淀, 博士后 
- *2019.09 - 2022.12*, <a href="https://www.scu.edu.cn/"><img class="svg" src="/images/SCU_logo.svg" width="20pt"></a> 四川大学 计算机学院, 四川成都, 博士 
- *2018.09 - 2019.06*, <a href="https://www.scu.edu.cn/"><img class="svg" src="/images/SCU_logo.svg" width="20pt"></a> 四川大学 计算机学院, 四川成都, 硕士
- *2014.09 - 2018.06*, <a href="https://www.scu.edu.cn/"><img class="svg" src="/images/SCU_logo.svg" width="20pt"></a> 四川大学 软件学院 & 吴玉章荣誉学院, 四川成都, 本科
 
<span class='anchor' id='-publications'></span>

# 📝 论文专利

## 📜 论文
---
- Jun Zhou<sup>#</sup>, Pilei Si<sup>#</sup>, Yan Zhang<sup>#</sup>, Jianqiong Song<sup>#</sup>, Tao He<sup>#</sup>, Qin Liu, Shaoqi Chen, Mengjie Tu, `Han Wang`, Qiang Guo, Xiaofeng Qi, Danli Zhang, Qi Zhang, Tingting Zhang, Linlin Pan, Shilin Li, Zhengzhong Tang, Julie Guo, Haitao Lan, Xue Li, Yan Tang, Min Tang, Qingyang Shen, Haiying Luo, Zhongbing Lang, Xiangqian Hu, Hui Du, Rongmei Tian, Xiaoxue Yang, Xiaoqin Gan, Fang Chen, Xuebin Liu, Wenqin Zhang, Qianrong Xie, Jie Zhang, Hang Yang, Xue Yang, Yuanli Kang, Minghao Xiong, Yuwei Zhang, Hengyan Liu, Meihua Wan, Yu Xiong, Tianhui Li, Chian Zhao, Hong Zhao<sup>\*</sup>, Xinwu Cui<sup>\*</sup>, Zhang Yi<sup>\*</sup>, Fanxin Zeng<sup>\*</sup>. A non-invasive end-to-end intelligent assistance system for breast ultrasound[J]. **Nature Communications**, 2026, 17:7301. [[网页]](https://www.nature.com/articles/s41467-026-73170-5)

- Fan Fan<sup>#</sup>, Bin Xi<sup>#</sup>, Xianghu Meng<sup>#</sup>, `Han Wang`<sup>#</sup>, Bowen Zhang, Qingbo Xu, Wei Feng, Wenfeng Gao, Xiaoman Wang, Yuji Wang, Hongbo Zhang<sup>\*</sup>, Feng Zhou<sup>\*</sup>, Zhenming Liu<sup>\*</sup>, Wenbiao Zhou<sup>\*</sup>, Bo Huang<sup>\*</sup>. Assessing conformation validity and rationality of deep learning-generated 3D molecules[J]. **Nature Communications**, 2026, 17:2481. [[网页]](https://doi.org/10.1038/s41467-026-69303-5)

- Wei Feng<sup>#</sup>, Lvwei Wang<sup>#</sup>, Zaiyun Lin<sup>#</sup>, Yanhao Zhu<sup>#</sup>, `Han Wang`, ianqiang Dong, Rong Bai, Huting Wang, Jielong Zhou, Wei Peng, Bo Huang<sup>\*</sup>, Wenbiao Zhou<sup>\*</sup>. Generation of 3D molecules in pockets via a language model[J]. **Nature Machine Intelligence**, 2024, 6(1): 62-73. [[网页]](https://doi.org/10.1038/s42256-023-00775-6)

- `Han Wang`<sup>#</sup>, Dan Jiang<sup>#</sup>, Haixian Zhang, Yujue Wang, Li Yang<sup>\*</sup>, David J Kerr<sup>\*</sup>, Zhang, Yi<sup>\*</sup>. An explainable coarse-to-fine survival analysis method on multi-center whole slide images[J]. **IEEE Transactions on Artificial Intelligence**, 2023, 5(3): 1316-1327. [[网页]](https://doi.org/10.1109/TAI.2023.3285855)

- `Han Wang`<sup>#</sup>, Fasheng Yi<sup>#</sup>, Jingling Wang, Zhang Yi, Haixian Zhang<sup>\*</sup>. RECISTSup: Weakly-supervised Lesion Volume Segmentation using RECIST Measurement[J]. **IEEE Transactions on Medical Imaging**, 2022, 41(7), 1849-1861. [[网页]](https://doi.org/10.1109/TMI.2022.3149168)

- `Han Wang`<sup>#</sup>, Hao Huang, Jingling Wang, Mingtian Wei, Zhang Yi, Ziqiang Wang<sup>\*</sup>, Haixian Zhang<sup>\*</sup>. An intelligent system of pelvic lymph node detection[J]. **International Journal of Intelligent Systems**, 2021, 36(8), 4088-4116. [[网页]](https://doi.org/10.1002/int.22452)

- `Han Wang`<sup>#</sup>, Haixian Zhang, Junjie Hu, Ying Song, Sen Bai<sup>\*</sup>, Zhang Yi<sup>\*</sup>. DeepEC: An error correction framework for dose prediction and organ segmentation using deep neural networks[J]. **International Journal of Intelligent Systems**, 2020, 35(12), 1987-2008. [[网页]](https://doi.org/10.1002/int.22280)

- `Han Wang`<sup>#</sup>, Junjie Hu, Ying Song, Lei Zhang, Sen Bai<sup>\*</sup>, Zhang Yi<sup>\*</sup>. Multi-view fusion segmentation for brain glioma on CT images[J]. **Applied Intelligence**, 2022, 52(7), 7890-7904. [[网页]](https://doi.org/10.1007/s10489-021-02784-7)

## 🧪 预印本
---
- `Han Wang`<sup>#</sup>, Dehua Lu<sup>#,\*</sup>, Weiping Lyu<sup>#</sup>, Siyu Xiu<sup>#</sup>, Cheng Shi<sup>#</sup>, Xiaonan Zhou, Bin Xi, Wei Feng, Yang Xiao, Yanming Chen, Haixian Zhang, Qi Li, Bo Huang<sup>\*</sup>, Zhenming Liu<sup>\*</sup>. A closed-loop reinforcement learning framework for rapid compound directed optimization[J]. **bioRxiv**, 2026. [[网页]](https://doi.org/10.64898/2026.08.24.745890)

- `Han Wang`<sup>#</sup>, Guanglong Sun<sup>#</sup>, Bowen Zhang<sup>#</sup>, Yang Wang<sup>#</sup>, Bin Xi<sup>#</sup>, Minjian Yang, Chuanyu Liu, Yuyang Ge, Fan Fan, Wei Feng, Yanhao Zhu, Yang Xiao, Yuji Wang, Zhenming Liu<sup>\*</sup>, Daohua Jiang<sup>\*</sup>, Huting Wang<sup>\*</sup>, Wenbiao Zhou<sup>\*</sup>, Bo Huang<sup>\*</sup>. A unified language model bridging de novo and fragment-based 3D molecule design delivers potent CBL-B inhibitors for cancer treatment[J]. **bioRxiv**, 2025. [[网页]](https://doi.org/10.1101/2025.11.13.688260)

- Bin Xi<sup>#</sup>, `Han Wang`<sup>#</sup>, Guanglong Sun<sup>#</sup>, Bowen Zhang<sup>#</sup>, Ruihan Mao, Yuyang Ge, Yang Wang, Jiangtao Zhang, Yiting Pan, Feng Zhou, Yuji Wang, Zhenming Liu, Daohua Jiang, Huting Wang, Wenbiao Zhou, Bo Huang<sup>\*</sup>. Pocket-based molecule generation with an SE(3)-equivariant language model leads to a potent and selective HPK1 inhibitor with *in vivo* efficacy[J]. **bioRxiv**, 2025. [[网页]](https://doi.org/10.1101/2025.09.23.678079)

- Zheng Wang<sup>#</sup>, Tianyi Wang<sup>#</sup>, Haixian Zhang<sup>\*</sup>, Zhenyuan Huang, Chengxi Zhao, Changfu Li, Tiannan Liu, Ding Bai, Xianglong Han<sup>\*</sup>, Hang Zhao<sup>\*</sup>, `Han Wang`<sup>\*</sup>. An SE(3)-equivariant Crystal Structure Prediction Framework for Prospective Identification and Development of Bioactive Nucleoside Self-Assembling Materials[J]. **bioRxiv**, 2026. [[网页]](https://doi.org/10.64898/2026.05.27.728070)

## 💡 专利
---
- `王晗`, 冯伟, 黄博, 周文彪, 肖洋, 朱彦浩, 董建强. 分子预测模型的训练方法及蛋白质口袋的处理方法: 北京市, CN118824355B[P]. 2025-02-14 [[网页]](https://kns.cnki.net/kcms2/article/abstract?v=2PoR0lTy6MMF0JaU5HdQD6VN5jWHWFnDTGt7hX-Ziqq93840HbLsTRcBGMVHd6BqKkW6kxDoW6F_5Wu2GAvRuEK32-Jl4fQcf5AC1bPERVqWCAY4NieIrn5IQAAEaoVaOZE913rOMnh4bhyIlhebsLt6-D0CFKU-gWLeVTZ8FRtpFRUJk6aF4A==&uniplatform=NZKPT&language=CHS)

- `王晗`, 江丹, 章毅, 杨丽, 大卫.詹姆斯.克尔, 李欣洋, 张海仙. 癌症预后生存预测方法、系统、计算机设备及存储介质: 四川省, CN115083574B[P]. 2022-12-06 [[网页]](https://kns.cnki.net/kcms2/article/abstract?v=2PoR0lTy6MPQFNDqPIBe5UoA_oAxibsxSPMf89fXI69iqd2M7uRYy0BAVIRkxUQ3yzJbOzr5eRe1cTLpPReVn5VJzt3HZy7JgKTzKXwmoOmIfB9eeP8jAn_OKe2AgPZfeJfvZF_aEd4ZmCKQyxaqM6DJeEoSnsbji7KgTE1RI7UvDhb7hl6dXg==&uniplatform=NZKPT&language=CHS)

- 田振华<sup>#</sup>, `王晗`<sup>#</sup>, 陶恒. 一种面向化学结构式识别的数据集构建方法和装置: 北京市, CN116721713B[P]. 2023-10-31 [[网页]](https://kns.cnki.net/kcms2/article/abstract?v=2PoR0lTy6MNluW4jYgXPVLei75PSyfxhAAhKFK2x_Odfx1q-KOffkj2054sshL-ZpnkzWGYQPYcrWBYtbUwYAT2Od-1YgCpXZqkADS_3N-quw7dEWKBnvAUznjZ1YgrxBYbFmUjLnEK_mu1qlrCeZbIr-5CMbEq9dt-Mk3U_U4sSGDWiN3EC8g==&uniplatform=NZKPT&language=CHS)

- 刘凌, 章毅, `王晗`, 陈思翰. 癫痫数据统计方法及装置: 四川省, CN109003680B[P]. 2021-04-09 [[网页]](https://kns.cnki.net/kcms2/article/abstract?v=2PoR0lTy6MOuMljUeyhi-GeSrqDPvw2yVR4YlR2pToXCDx6EJGuReCH411Se2H0CoHt5LjTOdGOUIPnxvIuF8C_pyE-Yy48k-URSfrCQ7sGC1pCQv904VdjVQbJ986RDg4wOrZRp4V7ahoxD6cEfXl7e6gACIbj-PXKJ1qq9bu1BgM0qH3LONA==&uniplatform=NZKPT&language=CHS)

- 章毅, 王自强<sup>#</sup>, `王晗`<sup>#</sup>, 魏明天, 张海仙, 孟文建, 王璟玲, 杨旭洋, 崔俊杰, 黄烁, 黄月瑶, 黄昊, 潘震. 一种基于先验知识的医学图像淋巴结检测方法: 四川省, CN112561912B[P]. 2021-06-01 [[网页]](https://kns.cnki.net/kcms2/article/abstract?v=2PoR0lTy6MPRy-zF1471caXaSRGBCojCmhTKGAEZdVVObj_cFClVsfKOZXwoJUJugFw_lXm1tXokFwWIBFn30qTgi3j1QpxLfcedgug3bUellyXgpBrMw8f_OE7mtXko8GqRThvYvIFn44u0ZSoKVrtsNYSwCCxszI8dzhC9H9RW4qXXPzPIvg==&uniplatform=NZKPT&language=CHS)

- 章毅, 王自强, `王晗`, 黄昊, 张海仙, 魏明天, 王璟玲, 邓祥兵, 陈帅华, 崔俊杰. 一种基于深度学习的盆骨及其动脉血管的多层级分割方法: 四川省, CN112489047B[P]. 2021-06-01 [[网页]](https://kns.cnki.net/kcms2/article/abstract?v=2PoR0lTy6MMCm0FBPNJ62W_UrZhx_PW06x0L56itgIufb4qnfJt75vvvnMRNG4jb1JN1pw1g9LX8IbEr58QtvV3gplNVcmLMYUmD7aYdz0pwo3HXPqnPjDB0mWIVbo5XQm1wQ_BfK8KkG9nIt-ESB3tVGpqcpejSeFPJo7svQRfSCNWBY1ZFnA==&uniplatform=NZKPT&language=CHS)

- 章毅, 王自强, `王晗`, 伍兵, 张海仙, 黄昊, 王璟玲, 曾涵江, 潘震, 朱昱州, 黄月瑶, 张许兵, 刘宇航. 一种多视角多尺度淋巴结假阳性抑制建模方法: 四川省, CN112669319B[P]. 2021-11-16 [[网页]](https://kns.cnki.net/kcms2/article/abstract?v=2PoR0lTy6MOvAwnxGG4NCBS9jL2BHKqBSlzSxZgiOwRlVPKF0AdgOt0mIGUzGUd9ucXHAg03CYjEAgwL3V73NAGGoV0XfxfnCzJdu9RA9bQUCrQEC3GEfgystbQdU0AsEDe63ZF9Uohh9kGXn7dEXHSABxg0WA2GXLCZkunkRJjxu11MIN-iDw==&uniplatform=NZKPT&language=CHS)

- 王自强, 章毅, 黄昊, 王璟玲, 曾涵江, 张海仙, 孟文建, `王晗`, 张许兵, 黄月瑶, 朱昱州, 潘震. 一种基于注意力机制神经网络的腹部淋巴结分区方法: 四川省, CN112494063B[P]. 2021-06-01 [[网页]](https://kns.cnki.net/kcms2/article/abstract?v=2PoR0lTy6MOWj-wiXhzx04AWqlQbZz5EShnmvbF_PCw-RI5o8gRVxnpDfuLY9nz9OrSdYbJMyVa9Ra1wBRQTPrRolRlIUKJGMd4F6jq3JNJmlNW8QkJr4IvF9BA4O807wwMuvSIAchBkx_jJpwQnMfwid35FE4C5Zp8YcDbH6dwjMuOLBZCC8w==&uniplatform=NZKPT&language=CHS)

- 章毅, `王晗`, 何涛, 王建勇, 周尧, 皮勇, 张蕾, 郭际香. 乳腺超声检查图像分级方法、装置、设备和存储介质: 四川省, CN114219807B[P]. 2022-07-12 [[网页]](https://kns.cnki.net/kcms2/article/abstract?v=2PoR0lTy6MNUWhzhdNV-KFQBaXQJ0rGDdVvvaYlZl7dfEVJD2kF0aXBnhNi_sbTZg8Cdw__WLErLLnHE8i_6SrH4DZJ8iwr5yHsdhFB4X0JovQV4y6xOqZoK-UfvB8Nxu6HtQ6SGbeyRI8a6fVkMra3GU_glclSCeeZsg55IFdpYYd9KrN05-Q==&uniplatform=NZKPT&language=CHS)

<span class='anchor' id='-funds'></span>

# 💰 基金项目
- *2027.01-2029.12*, 国家自然科学基金青年科学基金项目（C类）, 30万元, `主持`.
- *2026.07*, 2026年度国家资助博士后研究人员计划C档资助.
- *2026.01-2027.12*, 78批中国博士后科学基金面上项目, 8万元, `主持`.
- *2021.04-2023.03*, 四川省科技创新创业苗子工程, 8万元, `主持`.

<span class='anchor' id='-honors'></span>

# 🏅 荣誉奖项
- *2026.11*, 2026 iGEM Competition（Undergrad Section）, **金奖**, 四川大学 SCU-WestChina 队, `指导教师`（Instructor）, 法国巴黎
- *2026.10*, 第一届大学生生命科学挑战赛 西部赛区 研究生组, **三等奖**, 赛道一：AI大分子与多肽药物设计, 项目：AI闭环设计平台驱动淋巴管靶向多肽创制, `指导教师`, 四川大学

<span class='anchor' id='-professions'></span>

# 💻 工作经历
- *2023.01 - 2025.03*, 北京望石智慧科技有限公司, 北京











