<!-- -->
- <span class="badge">ACM MM 2018</span> **Monocular Camera Based Real-Time Dense Mapping Using Generative Adversarial Network** <br>
  <span class="paper-authors" markdown="1">
  [Xin Yang], [Jingyu Chen], [Zhiwei Wang], <span class="underline"><b>[Qiaozhe Zhang]</b></span>, [Wenyu Liu], Chunyuan Liao, [Kwang-Ting Cheng] <br>
  </span>
  Proceedings of the 26th ACM international conference on Multimedia (ACM MM), 2018 <br>
  <div class="newbadges" id="tabs" data-open="">
  <button class="newbadge green"  type="button" data-tab="bib">bib</button>
  <button class="newbadge orange" type="button" data-tab="abstract">abstract</button>
  <a class="newbadge blue" href="https://drive.google.com/file/d/1xjo4Ghima4qP_VZGdxzn4ZjHPHkDqjnW/view" target="_blank" rel="noopener">pdf</a>
  </div>
  <div id="bib" class="bibbox"><pre><code class="language-bibtex">@inproceedings{yang2018monocular,
        title={Monocular camera based real-time dense mapping using generative adversarial network},
        author={Yang, Xin and Chen, Jinyu and Wang, Zhiwei and Zhang, Qiaozhe and Liu, Wenyu and Liao, Chunyuan and Cheng, Kwang-Ting},
        booktitle={Proceedings of the 26th ACM international conference on Multimedia},
        pages={896--904},
        year={2018}
}</code></pre></div>
  <div id="abstract" class="bibbox"><pre><code class="language-bibtex">Monocular simultaneous localization and mapping (SLAM) is a key enabling technique for many computer vision and robotics applications. However, existing methods either can obtain only sparse or semi-dense maps in highly-textured image areas or fail to achieve a satisfactory reconstruction accuracy. In this paper, we present a new method based on a generative adversarial network,named DM-GAN, for real-time dense mapping based on a monocular camera. Specifcally, our depth generator network takes a semidense map obtained from motion stereo matching as a guidance to supervise dense depth prediction of a single RGB image. The depth generator is trained based on a combination of two loss functions, i.e. an adversarial loss for enforcing the generated depth maps to reside on the manifold of the true depth maps and a pixel-wise mean square error (MSE) for ensuring the correct absolute depth values. Extensive experiments on three public datasets demonstrate that our DM-GAN signifcantly outperforms the state-of-the-art methods in terms of greater reconstruction accuracy and higher depth completeness.</code></pre></div>

{% include paper_md/author_links.md %}
