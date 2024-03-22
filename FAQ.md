# HCP Pipelines Frequently Asked Questions

## 1. Why were the HCP Pipelines generated?

The HCP Pipelines reflect a concerted effort to improve the spatial accuracy of MRI
data preprocessing so that the HCP Consortium and HCP Users can take full advantage
of the high quality HCP data acquired for each of four modalities (structural MRI,
resting-state fMRI, task-fMRI, and diffusion MRI). Another major goal was to improve
the accuracy (and thereby validity) of cross-subject and cross-study spatial comparisons.
This resulted in the development of the CIFTI Grayordinates standard space, which
brings the advantages of surface-based cortical analyses into a whole-brain analysis
framework.

## 1. HCPパイプラインはなぜ生成されたのですか？
HCPパイプラインは、MRIデータの前処理の空間的な精度を向上させるための努力の結晶です。HCPコンソーシアムとHCPユーザーが4つのモダリティ（構造MRI、安静時fMRI、タスクfMRI、拡散MRI）それぞれで取得された高品質なHCPデータを十分に活用できるようにすることが目的です。もう一つの主な目的は、被験者間および研究間の空間的な比較の精度（そしてそれによる妥当性）を向上させることでした。これは、CIFTI Grayordinates標準空間の開発につながりました。これにより、脳表ベースの皮質解析の利点を全脳解析の枠組みに持ち込むことができます。

## 2. What are CIFTI files and the Grayordinates standard space?

An overarching purpose of CIFTI files is to allow spatial models of MRI data to
better match the anatomical structures of the brain. The sheet-like cerebral cortex
is better modeled as a surface mesh, whereas the globular subcortical nuclei are
better modeled as volume parcels [Glasser et al., 2013](http://www.ncbi.nlm.nih.gov/pubmed/23668970).
(Cerebellar cortex is also a sheet, but unfortunately cannot yet be accurately segmented in
individual subjects, so it is included as a volume parcel.) A space containing
both cortical surface vertices and subcortical volume voxels is made up of grayordinates.
The HCP uses a 2mm standard space made up of 91,282 grayordinates (2mm average
spacing between surface vertices and 2mm isotropic voxels). Besides allowing for
more precise analyses of brain MRI data, the grayordinates space markedly reduces
the data storage, computational, and memory requirements for high spatial and
temporal resolution data, by only storing the minimum data of interest.

## 2. CIFTIファイルとGrayordinates標準空間とは何ですか？

CIFTIファイルの包括的な目的は、MRIデータの空間モデルを脳の解剖学的構造により適合させることです。シート状の大脳皮質は表面メッシュとしてモデリングする方が適しており、球状の皮質下核は体積をもつ領域としてモデリングする方が適しています[Glasser et al., 2013](http://www.ncbi.nlm.nih.gov/pubmed/23668970)。(小脳皮質もシート状ですが、残念ながら個々の被験者で正確に区分けすることはまだできないため、体積をもつ領域として含まれています。)　皮質のサーフェスの頂点と皮質下のボクセルの両方を含む空間からgrayordinatesが構成されます。HCPは、91,282のgrayordinatesからなる2mmの標準空間を使用しています（頂点間距離が2mmと1辺2mmの等方性ボクセル）。精密な脳MRIデータの解析を可能にするだけでなく、grayordinates空間は、最小限のデータを保存することで、空間分解能および時間分解能が高いデータのデータ容量、計算、およびメモリ要件を著しく削減することができます。

## 3. What MRI data do I need to use the HCP Pipelines?

* For structural analysis, one needs a high-resolution 3D (<=1mm) T1w image
  and either a high-resolution 3D (<=1mm) T2w image or a high-resolution 3D
  (<=1mm) FLAIR image. Higher than 1mm resolution is recommended if possible
  (e.g. <=0.8mm). FatSat is recommended for the T1w image. Scanner-based
  intensity normalizations (like Siemens PreScan Normalize) must be either
  on for both T1w and T2w images or off for both.

* For functional analysis, one needs an fMRI timeseries (if the scans are
  multi-band, it is highly recommended to save the single-band reference scan)
  and either a standard gradient echo field map (magnitude and phase difference)
  or a spin echo field map (two phase encoding direction reversed spin echo
  volumes with the same geometrical and echo spacing parameters as the fMRI
  timeseries). High spatial (<=2.5mm) and temporal (TR<=1s) resolution fMRI
  data is recommended.

* For diffusion analysis, one needs phase encoding direction reversed diffusion
  data. High spatial (<=1.5mm) and angular (>=120 directions) resolution diffusion
  data is recommended with multiple shells that include a higher bvalue (>=1500).

* Functional and diffusion preprocessing also require the scans needed for
  structural preprocessing.

* For the Siemens HCP 3T Connectom scanner, we found the 32-channel head coil and 
  higher maximum gradient strength to be very helpful.
 
  * The use of Connectom when referring to the scanner itself is not a typographical error.
    Siemens considers the custom 3T scanner used for the Human Connectome Project to be the
    "Connectom" scanner.

## 3. HCPパイプラインを使用するために必要なMRIデータは何ですか？

* 構造解析のためには、高解像度（1mm以下）の3DT1強調画像と、高解像度（1mm以下）の3DT2強調画像または高解像度（1mm以下）の3DFLAIR画像が必要です。可能であれば1mmより高解像度が推奨されます（例：0.8mm以下）。T1強調画像にはFatSatが推奨されます。スキャナーに搭載されている信号値補正（例えばSiemens PreScan Normalizeのようなもの）は、T1wとT2wの画像の両方でオンにするか、または両方でオフである必要があります。

* 機能解析のためには、fMRI時系列データ（スキャンがマルチバンドの場合、シングルバンド参照スキャンを保存することを強く推奨します）と、標準のgradient echo フィールドマップ（magnitude と phase difference）または spin echo フィールドマップ（同じ幾何学的および撮像パラメータを持つ2つの位相エンコーディング方向が反対のスピンエコー）のいずれかが必要です。高空間（2.5mm以下）および時間（TR 1s以下）解像度のfMRIデータが推奨されます。

* 拡散解析のためには、位相エンコーディング方向が反転した拡散データが必要です。高空間解像度（1.5mm以下）および印加軸が大きな（120方向以上）拡散データが推奨され、1500以上のb値を含む複数のシェルが推奨されます。

* 機能的および拡散前処理には、構造前処理に必要なスキャンも必要です。

* Siemens HCP 3T Connectomスキャナーについては、32チャンネルのヘッドコイルと、より高い最大勾配強度が非常に役立つことがわかりました。

    * スキャナー自体を指してConnectomを使用することは、誤植ではありません。Siemensは、Human Connectome Project用に使用されるカスタム3Tスキャナーを"Connectom"スキャナーと考えています。

## 4. Why are field maps required?

Because the HCP pipelines aim to improve spatial accuracy and localization,
any distortions present in the images need to be corrected. Accurate
registration of EPI fMRI or diffusion data to the structural scans requires
correction for geometric distortion in the EPI scans.

## 4. フィールドマップはなぜ必要なのですか？

HCPパイプラインは空間精度と局所化を改善することを目指しているため、画像内に存在するあらゆる歪みを修正する必要があります。EPI fMRIや拡散データを構造スキャンに正確に位置合わせするには、EPIスキャンにおける幾何学的歪みの修正が必要です。

## 5. What if I don't have a field map in my previously acquired data?

It may be possible to attain much of the distortion correction using a group
average field map (e.g., from a different set of subjects), and this capability
may become available in a future pipelines release.

## 5. 以前に取得したデータにフィールドマップがない場合はどうなりますか？

例えば異なる被験者セットからのグループ平均フィールドマップを生成し、歪み修正の多くを達成することが可能かもしれません。この機能は将来のパイプラインリリースで利用可能になるかもしれません。

## 6. Why is a 3D T2w or 3D FLAIR required?

These images are used for bias field correction, improvements in
FreeSurfer-generated pial surfaces, and generation of cortical myelin maps.
If myelin maps are important, a T2w scan is preferred over a FLAIR, whereas
if lesion segmentation is more important, a user may prefer a FLAIR. Myelin
maps are quite helpful for localizing some cortical areas, even on an
individual subject basis.  (Glasser & Van Essen, J Neuroscience, 2011;
Van Essen & Glasser, Neuroimage, 2013).

## 6. 3D T2wまたは3D FLAIRが必要な理由は何ですか？

これらの画像は、バイアスフィールド補正、FreeSurferによって生成された脳表の改善、および皮質ミエリンマップの生成に使用されます。ミエリンマップが重要である場合、FLAIRよりもT2wスキャンが好まれますが、病変のセグメンテーションがより重要である場合、ユーザーはFLAIRを好むかもしれません。ミエリンマップは、個々の被験者に基づいても、いくつかの皮質領域を局在化するのに非常に役立ちます。（Glasser & Van Essen, J Neuroscience, 2011; Van Essen & Glasser, Neuroimage, 2013）。


## 7. Can I use the HCP Pipelines to reprocess the HCP data?

Yes, but for the gradient nonlinearity correction [(Jovicich et al., 2006)](https://surfer.nmr.mgh.harvard.edu/pub/articles/jovicich_neuroimage_2006.pdf) you'll need to get the correction coefficients for the WU-customized 'Connectom' scanner (using the "SC72C" gradient coil) from Siemens, since these coefficients are considered to be proprietary information. To access these coefficients, your institution must have a research agreement or be willing to sign a non-disclosure agreement with the vendor. Please contact: 

For USA: [Yulin Chang](mailto:yulin.chang@siemens-healthineers.com)

For rest of world: [Martin Stoltnow](mailto:martin.stoltnow@siemens-healthineers.com)

The gradient unwarping code used by the HCP Pipelines is a customized version of the code originally published by Krish Subramaniam (but no longer actively maintained). The HCP-customized version is available at
[https://github.com/Washington-University/gradunwarp/releases](https://github.com/Washington-University/gradunwarp/releases).

## 8. What is gradient nonlinearity correction?

MRI scanners use gradients in the magnetic field to define the space of the image.
These gradients are intended to be linear (i.e. have a constant slope). In practice
this is not attainable, resulting in spatial distortions. The HCP 3T Connectom
scanner has greater distortions than do more standard scanners because of design
tradeoffs for this customized scanner.

All scanners have some level of gradient distortion. Therefore, for maximal anatomical
fidelity and for comparing data across scanners (which will very likely have different
gradient distortion levels), we encourage researchers to obtain gradient distortion
coefficients and perform gradient distortion correction (GDC) [(Jovicich et al., 2006)](https://surfer.nmr.mgh.harvard.edu/pub/articles/jovicich_neuroimage_2006.pdf). For Siemens scanners,
the gradient coefficients are available on the scanner
(<code>C:\MedCom\MriSiteData\GradientCoil\coeff.grad</code>).

Users of the HCP Pipelines may opt not to perform gradient distortion correction.
For example, if a scanner is used in which the images are collected in a region
of the magnet bore in which the gradients have very linear performance over
the imaging field of view. The HCP Pipelines provide options which can be used
to turn off gradient distortion correction.

## 9. What if I want to process non-human primate (NHP) data with the HCP Pipelines?

We hope to release the FreeSurferNHP pipeline, along with monkey and chimpanzee
anatomical templates, in the future.  The image acquisition requirements are the
same as for humans, except that spatial resolution should be higher, if possible.

## 10. What if I want to process pediatric data using HCP Pipelines?

At younger ages, children's heads are different enough from adults' heads to make
the initial alignment stages of the HCP Pipelines less robust when using adult volume
templates. It may be necessary to make age-specific templates for children under a
certain age. Once the initial alignments are robustly achieved, the HCP Pipelines
will perform similarly to adults (assuming typical T1w contrast is present).

We are planning to examine the robustness of the current pipelines in 4-6 year
olds as part of the piloting phase for the LifeSpan project.

## 11. What if I want to process 7T data with the HCP Pipelines?

Currently it is necessary to acquire the structural data on a 3T scanner (mainly because
of SAR limitations on 7T scanners, making the T2w or FLAIR scans hard to acquire).
Then fMRI or diffusion data can be acquired on the 7T scanner. Gradient distortion correction
is required if combining 3T and 7T data. Additionally, there may be further pipeline
modifications directed at combining 3T and 7T data in the same subjects.

## 12. What is the status of MultiModal Surface Matching (MSM)?

The current release of the HCP Pipeline Scripts aligns surfaces to template spaces
using MSM; specifically the refined 2018 version ([Robinson et al., <i>Neuroimage</i>, 2018][RobinsonEtAl2018]),
which builds upon ([Robinson et al., <i>Neuroimage</i>, 2014][RobinsonEtAl2014]).
MSM offers improvements over standard FreeSurfer-based alignment in that there is
substantially less surface distortion and improved alignment of cortical areas
across subjects.

The PostFreeSurfer phase of Structural Preprocessing uses cortical folding only-based registration (MSMSulc).

Subsequent to Functional Preprocessing and ICA+FIX processing, re-registration is performed in the MSMAll
pipeline using cortical folding along with myelin map and resting state functional information (MSMAll).

The MSM code is available at:
[https://github.com/ecr05/MSM_HOCR](https://github.com/ecr05/MSM_HOCR).
For compiled MSM binaries see:
[https://github.com/ecr05/MSM_HOCR/releases](https://github.com/ecr05/MSM_HOCR/releases).

## 12. 
MultiModal Surface Matching（MSM）の状況はどうですか？

現在のHCP Pipelineスクリプトでは、MSMを使用して表面をテンプレート空間に位置合わせ (align) させています。具体的には、改良された2018年版（[Robinson et al., <i>Neuroimage</i>, 2018][RobinsonEtAl2018]）を使用しており、これは（[Robinson et al., <i>Neuroimage</i>, 2014][RobinsonEtAl2014]）に基づいて構築されています。MSMは、従来のFreeSurferベースの位置合わせ (align) に比べて、表面の歪みが大幅に少なく、被験者間での皮質領域の位置合わせが改善されるという利点があります。

構造画像の前処理におけるPostFreeSurferでは、皮質の折り畳みのみに基づく位置合わせ(registration)（MSMSulc）が使用されます。

機能画像の前処理およびICA+FIX処理の後、MSMAllパイプラインでは、皮質の折り畳みに加えて、ミエリンマップおよび休息状態機能情報（MSMAll）を用いたre-registrationが行われます。

MSMのコードは以下で利用可能です：
[https://github.com/ecr05/MSM_HOCR](https://github.com/ecr05/MSM_HOCR).
コンパイルされたMSMバイナリについては、以下を参照してください：
[https://github.com/ecr05/MSM_HOCR/releases](https://github.com/ecr05/MSM_HOCR/releases).


## 13. What is next for the HCP Pipelines?

The HCP Pipelines provide a framework for substantially improved spatial localization
of MRI data, particularly across subjects and studies. That said, further substantial
improvements are possible though better MSM surface registration based on areal features
rather than just cortical folding patterns (as used by MSMSulc and FreeSurfer). We hope
to release another MSM-based pipeline for areal-feature-based registration (using myelin
maps and resting state networks) together with HCP data aligned with this pipeline in
the future.

## 14. How do I learn more about the HCP Pipelines and cite them?

Glasser MF, Sotiropoulos SN, Wilson JA, Coalson TS, Fischl B, Andersson JL, Xu J, Jbabdi S,
Webster M, Polimeni JR, Van Essen DC, Jenkinson M, WU-Minn HCP Consortium. The minimal
preprocessing pipelines for the Human Connectome Project. <i>Neuroimage</i>. 2013 Oct 15;80:105-24.
PubMed PMID: [23668970][GlasserEtAl]; PubMed Central PMCID: PMC3720813.

## 15. What can I do about mris_make_surfaces giving me a "cannot open shared object file" error?

Please read the following [post](http://www.mail-archive.com/hcp-users@humanconnectome.org/msg00782.html) to the HCP-Users email list.

## 16. I have a question not listed here about the HCP Pipelines, where do I ask it?

Search the [hcp-users archive][hcp-users-archive] first.  If you don't find the answer from searching, then subscribe to the HCP-Users email list at
[http://humanconnectome.org/contact/#subscribe](http://humanconnectome.org/contact/#subscribe) on the bottom right of the page,
then send a message to the list at [hcp-users@humanconnectome.org](mailto:hcp-users@humanconnectome.org).

<!-- References -->

[GlasserEtAl]: http://www.ncbi.nlm.nih.gov/pubmed/23668970
[JovicichEtAl]: https://surfer.nmr.mgh.harvard.edu/pub/articles/jovicich_neuroimage_2006.pdf
[RobinsonEtAl2018]: https://www.ncbi.nlm.nih.gov/pubmed/29100940
[RobinsonEtAl2014]: https://www.ncbi.nlm.nih.gov/pubmed/24939340
[hcp-users-archive]: https://www.mail-archive.com/hcp-users@humanconnectome.org/