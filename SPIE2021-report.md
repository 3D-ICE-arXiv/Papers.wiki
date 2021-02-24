# 1. 機械学習に関する応用の話
## 1.1 multi-class segmentation
論文としての質は明らかにMICCAIの方が上であるが、それぞれの手法に関しては参考にすべき点はある。気がする。 Multi segmentationの話
[分岐部ネタ](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/11602/1160214/Segmentation-of-side-branch-regions-in-intravascular-images-using-multi/10.1117/12.2580473.full?webSyncID=53be279e-44a0-9914-c41c-d7c0ba50671d&sessionGUID=79637797-52e0-2b00-549c-7727bbd327c5&_ga=2.103676105.87572192.1613508178-961694106.1611638288&_gac=1.57178456.1612834147.Cj0KCQiA34OBBhCcARIsAG32uvNjA1A2DnsIDY_W36Xisy6Tmu9kYyH1VvmeMa5urTmMS2HrqWh78fAaAiSdEALw_wcB)
- [ ] 11596-13
- [ ] 11596-23
- [ ] 11596-66
- [ ] 11596-68
- [ ] 11596-70
- [ ] 11596-71
- [ ] 11596-82
- [ ] Medical Imaging 2021: Image-Guided Procedures, Robotic Interventions, and Modeling, 115980M
- [ ] SPIE 11598, Medical Imaging 2021: Image-Guided Procedures, Robotic Interventions, and Modeling, 115980N
- [ ] https://github.com/3D-ICE-arXiv/Papers/issues/195

## 1.2 catheter(Needle) detectionのような細いdetectionに使えそうなネタ
# 2. virtual in silico trialも絡めたFDAの話
- [11599の基調講演](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/11599/2586556/The-Evidence-Needed-to-Adopt-Artificial-Intelligence-into-Clinical-Practice/10.1117/12.2586556.full)
- 11595-94
- [11595基調講演](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/11595/2585711/Radiomics--Transforming-Standard-Imaging-into-Mineable-Data-for-Diagnostic/10.1117/12.2585711.full)
- 11595-22とかも
# 3. NON-MLの話(MITRAL VALVEの話)
- [11598の基調講演](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/11598/2586356/Development-of-integrated-patient-specific-models-of-the-mitral-valve/10.1117/12.2586356.full)

# 4. クレモン論文の方針
SPIE2021にはImage- Guided Procedures, Robotic Interventions, and ModelingのセクションにSystemの論文を発表したものの、Acceptされないという結果におわった。Segmentationを内容から３Dを構築し、その精度を計測するというものであった。査読結果を以下に示すが、どのように画像を取得したかという詳細の記述をおろそかにした点に問題があると思われる。2022年のSPIEに再度投稿を計画しており、今回の査読結果を受けて、アクセプトされる論文を提出予定である。
- Rating: 1 (Reject) 
> * No references are included. <br>
> * Important details missing: <br>
> ** How do you obtain positional information of the ICE-catheter and how do you use it? <br>
> ** The suitability of the developed phantoms is not discussed <br>
> * Some statements questionable, e.g. TEE does not need to be performed under general anesthesia <br>
> - In this work, the authors present a framework for generating a 3D volumetric visualization of the atrial septum from 2D ultrasound planes. Is the 2D ultrasound tracked? This is not mentioned. If not, how are the locations of the 2D frames in the 3D volume determined? The authors indicate the goal of this work is real-time display but no specific timing information is provided. The work is preliminary, but potentially promising. It may be best suited as a poster presentation. 


<img src="https://user-images.githubusercontent.com/73802219/108639299-27d51a00-74d7-11eb-8314-aa3cff97ddbf.png" width=50%>

- SPIEにはソフトウェアまで含めたシステム提案の話が少ない印象
	1. やってみましたというアカデミック系の学会であることが理由か?<br>
　　　 　やってみました大会の人々、日本勢もいる。評価すらされていない論文もある。<br>
　　　　 ３Ｄ＋ＡＩのみで行けてしまう？<br>
* https://github.com/3D-ICE-arXiv/Papers/issues/186
* https://github.com/3D-ICE-arXiv/Papers/issues/187
* https://github.com/3D-ICE-arXiv/Papers/issues/188
* https://github.com/3D-ICE-arXiv/Papers/issues/192
* https://github.com/3D-ICE-arXiv/Papers/issues/193
https://github.com/3D-ICE-arXiv/Papers/issues/198
https://github.com/3D-ICE-arXiv/Papers/issues/199
	2. 他のセッションも見てみる
- 選択肢はいくつかある 
	1. SPIEやMICCAIに出す 
	2. [IUS2021](https://2021.ieee-ius.org/)のようなソフトウェアまで考慮に入れた学会に出す
	3. ConferenceでなくJournalに出す
		- [GEが出した4DICEの論文](https://ieeexplore.ieee.org/abstract/document/7589037)

# 4. Catheter detection/SegmentationCatheter detection/Segmentation論文の方針
* https://github.com/3D-ICE-arXiv/Papers/issues/189
* https://github.com/3D-ICE-arXiv/Papers/issues/190

# 5. その他(他社動向 あれば)
- ポータブル超音波 Butterfly networkとか??

# Biomedical Applications in Molecular, Structural, and Functional Imaging
### NEUROLOGICAL IMAGING 
脳幹のSegmentation
https://github.com/3D-ICE-arXiv/Papers/issues/195

### VASCULAR AND PULMONARY IMAGING
下肢の病変特定技術
https://github.com/3D-ICE-arXiv/Papers/issues/194

### INNOVATIONS IN IMAGE PROCESSING
https://github.com/3D-ICE-arXiv/Papers/issues/196

### NOVEL IMAGING METHODS
https://github.com/3D-ICE-arXiv/Papers/issues/197