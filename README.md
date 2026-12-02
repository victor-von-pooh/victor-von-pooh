<!-- ===================== HEADER ===================== -->
<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1b27,45:7aa2f7,100:bb9af7&height=220&section=header&text=Hiroki%20Akita&fontSize=64&fontColor=ffffff&fontAlignY=36&animation=fadeIn&desc=3D%20Vision%20%C3%97%20Machine%20Learning%20%C3%97%20Quantum&descSize=20&descAlignY=58" />
</p>

<p align="center">
  <a href="https://github.com/victor-von-pooh">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=7AA2F7&center=true&vCenter=true&width=640&lines=Reconstructing+the+world+in+Gaussians+%F0%9F%A7%8A;From+AR+camera+poses+to+3D+point+clouds+%F0%9F%93%B1;GNN+%C3%97+Combinatorial+Optimization+%F0%9F%95%B8%EF%B8%8F;Building+PyTorch+training+infra+from+scratch+%F0%9F%94%A5;Exploring+Quantum+Computing+with+Qiskit+%E2%9A%9B%EF%B8%8F" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/victor-von-pooh"><img src="https://img.shields.io/github/followers/victor-von-pooh?label=Followers&style=for-the-badge&logo=github&logoColor=white&labelColor=1a1b27&color=7aa2f7" /></a>
  <a href="https://qiita.com/Hiroki_Akita"><img src="https://img.shields.io/badge/Qiita-Hiroki__Akita-55C500?style=for-the-badge&logo=qiita&logoColor=white&labelColor=1a1b27" /></a>
  <a href="https://github.com/victor-von-pooh"><img src="https://komarev.com/ghpvc/?username=victor-von-pooh&label=Profile%20Views&style=for-the-badge&color=bb9af7&labelColor=1a1b27" /></a>
</p>

<p align="center">
  <a href="https://qiita.com/Hiroki_Akita"><img height="20" src="https://qiita-badge.apiapi.app/s/Hiroki_Akita/posts.svg" /></a>
  <a href="https://qiita.com/Hiroki_Akita"><img height="20" src="https://qiita-badge.apiapi.app/s/Hiroki_Akita/contributions.svg" /></a>
</p>

<!-- ===================== ABOUT ===================== -->
## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Hand%20gestures/Waving%20Hand.png" width="32" /> About Me

```python
class HirokiAkita:
    def __init__(self):
        self.handle   = "victor-von-pooh"
        self.location = "Japan 🇯🇵"
        self.focus    = [
            "3D Gaussian Splatting",       # scratch 実装から feed-forward 推論まで
            "3D Reconstruction / SfM",     # AR camera pose × multi-view images
            "Graph Neural Networks",       # GNN × 組合せ最適化で点群を削減
            "Mathematical Optimization",
            "Quantum Computing",           # Qiskit / QCoder
        ]
        self.now      = "Feed-forward 3DGS from AR-guided embeddings"
        self.writing  = "https://qiita.com/Hiroki_Akita"

    def motto(self) -> str:
        return "Build it from scratch, then make it fast."
```

<!-- ===================== TECH STACK ===================== -->
## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Hammer%20and%20Wrench.png" width="32" /> Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,pytorch,sklearn,kotlin,androidstudio,ts,react,vite&theme=dark" />
  <br/>
  <img src="https://skillicons.dev/icons?i=linux,bash,git,github,githubactions,vscode,md&theme=dark" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Gaussian_Splatting-7aa2f7?style=flat-square&logo=threedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/ARCore-4285F4?style=flat-square&logo=google&logoColor=white" />
  <img src="https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white" />
  <img src="https://img.shields.io/badge/NetworkX-2C5BB4?style=flat-square&logoColor=white" />
  <img src="https://img.shields.io/badge/Qiskit-6929C4?style=flat-square&logo=qiskit&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" />
</p>

<!-- ===================== PIPELINE ===================== -->
## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Light%20Bulb.png" width="32" /> Research Pipeline

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1a1b27','primaryTextColor':'#c0caf5','primaryBorderColor':'#7aa2f7','lineColor':'#bb9af7','fontFamily':'Fira Code, monospace'}}}%%
flowchart LR
  A["📱 ARCore_fetcher<br/>multi-view images + camera poses"] --> B["🕸️ GNN_Colmap<br/>SfM sparse reconstruction"]
  B --> C["🧊 ZeroGS<br/>3DGS from scratch"]
  C --> D["🚀 Feed-forward 3DGS<br/>AR-guided embeddings"]
  A -. camera poses .-> D
  classDef now fill:#bb9af7,stroke:#7aa2f7,color:#1a1b27,stroke-width:2px
  class D now
```

<!-- ===================== PROJECTS ===================== -->
## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Rocket.png" width="32" /> Featured Projects

<table>
  <tr>
    <th align="left">🧊 3D Vision</th>
    <th align="left">🧠 ML Infrastructure</th>
  </tr>
  <tr valign="top">
    <td width="50%">
      <b><a href="https://github.com/victor-von-pooh/ZeroGS">ZeroGS</a></b><br/>
      <sub>Gaussian Splatting を Python のみでスクラッチ実装</sub><br/><br/>
      <b><a href="https://github.com/victor-von-pooh/GNN_Colmap">GNN_Colmap</a></b><br/>
      <sub>COLMAP の SfM 疎復元を GNN で再実装</sub><br/><br/>
      <b><a href="https://github.com/victor-von-pooh/ARCore_fetcher">ARCore_fetcher</a></b><br/>
      <sub>ARCore で多視点画像 + カメラ姿勢を撮影・書き出す Android アプリ</sub><br/><br/>
      <b><a href="https://github.com/victor-von-pooh/Translucent">Translucent</a></b><br/>
      <sub>BiRefNet による完全オンデバイス背景除去アプリ</sub>
    </td>
    <td width="50%">
      <b><a href="https://github.com/victor-von-pooh/ML-Found">ML-Found</a></b><br/>
      <sub>config から PyTorch モデルを自動学習させる基盤</sub><br/><br/>
      <b><a href="https://github.com/victor-von-pooh/ML-Dashboard">ML-Dashboard</a></b><br/>
      <sub>ML-Found の実験結果を比較するローカル Web アプリ</sub><br/><br/>
      <b><a href="https://github.com/victor-von-pooh/OddNN">OddNN</a></b><br/>
      <sub>ちょっと変わったニューラルネットワークのクラス集</sub><br/><br/>
      <b><a href="https://github.com/victor-von-pooh/arXiv_finder">arXiv_finder</a></b><br/>
      <sub>arXiv の論文をまとめるツール</sub>
    </td>
  </tr>
  <tr>
    <th align="left" colspan="2">⚛️ Quantum Computing</th>
  </tr>
  <tr valign="top">
    <td width="50%">
      <b><a href="https://github.com/victor-von-pooh/QuantumComputingForOptimization">QuantumComputingForOptimization</a></b><br/>
      <sub>Qiita「Qiskit を使った量子最適化アルゴリズムの応用へ」対応リポジトリ</sub>
    </td>
    <td width="50%">
      <b><a href="https://github.com/victor-von-pooh/OneHot">OneHot</a></b><br/>
      <sub>Qiskit で W 状態を生成</sub>
    </td>
  </tr>
</table>

<!-- ===================== STATS ===================== -->
## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Bar%20Chart.png" width="32" /> GitHub Stats

<p align="center">
  <img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=victor-von-pooh&theme=tokyonight" />
</p>

<p align="center">
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=victor-von-pooh&theme=tokyonight" />
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=victor-von-pooh&theme=tokyonight&utcOffset=9" />
</p>

<p align="center">
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=victor-von-pooh&theme=tokyonight" />
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=victor-von-pooh&theme=tokyonight" />
</p>

<p align="center">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=victor-von-pooh&theme=tokyo-night&bg_color=1a1b27&color=7aa2f7&line=bb9af7&point=c0caf5&area=true&area_color=7aa2f7&hide_border=true&radius=8" />
</p>

<!-- ===================== STREAK ===================== -->
## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Fire.png" width="32" /> Streak

<p align="center">
  <img width="100%" src="https://streak-stats.demolab.com?user=victor-von-pooh&theme=tokyonight&hide_border=true&background=1a1b27&ring=bb9af7&fire=bb9af7&currStreakLabel=7aa2f7&date_format=Y.n.j" />
</p>

<!-- ===================== CONTRIBUTIONS ===================== -->
## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Animals/Snake.png" width="32" /> Contributions

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/victor-von-pooh/victor-von-pooh/output/profile-night-view.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/victor-von-pooh/victor-von-pooh/output/profile-green-animate.svg" />
    <img alt="3D contribution calendar" src="https://raw.githubusercontent.com/victor-von-pooh/victor-von-pooh/output/profile-night-view.svg" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/victor-von-pooh/victor-von-pooh/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/victor-von-pooh/victor-von-pooh/output/github-snake.svg" />
    <img alt="contribution snake" src="https://raw.githubusercontent.com/victor-von-pooh/victor-von-pooh/output/github-snake-dark.svg" />
  </picture>
</p>

<!-- ===================== FOOTER ===================== -->
<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1b27,45:7aa2f7,100:bb9af7&height=120&section=footer" />
</p>
