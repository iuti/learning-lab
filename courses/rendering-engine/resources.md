# Rendering Engine — 教材カタログ

確認日：2026-12-17。すべてリンク参照。最初から通読する必要はない。レッスンの必要箇所を参照し、読了状況は実際の学習後に更新する。

| ID | 教材 | 適用範囲 | 使い方 | 状態 |
|---|---|---|---|---|
| RES-01 | [LearnOpenGL](https://learnopengl.com/) | R01–R04 | 三角形、座標系、シェーディング、PBR、Deferredなどの実装例。APIが異なっても概念を参照 | 未読 |
| RES-02 | [Scratchapixel](https://www.scratchapixel.com/) | R01・R03 | レンダリング原理・射影・ラスタライズの理解 | 未読 |
| RES-03 | [TinyRenderer](https://github.com/ssloy/tinyrenderer) | R01・R02 | ソフトウェアラスタライザーの内部を確認。必要な章だけ | 未読 |
| RES-04 | [WebGPU Fundamentals](https://webgpufundamentals.org/webgpu/lessons/) | R01-02・R02・R03・R06 | Command Encoder、Queue Submit、Buffer、Binding、描画、Computeの実装と実験 | 未読 |
| RES-05 | [Khronos Vulkan Tutorial](https://docs.vulkan.org/tutorial/latest/) | R01-02・R02・R05・R06 | OverviewとFrames in flightで命令・提出・表示・並行実行を理解。Vulkan選択時はセットアップ・同期・描画 | 未読 |
| RES-06 | [glTF 2.0 Registry](https://registry.khronos.org/glTF/) | R03・R07 | アセットロードの仕様確認 | 未読 |
| RES-07 | [Catlike Coding: Custom SRP](https://catlikecoding.com/unity/tutorials/custom-srp/) | R04・R05 | Unityでのパス・Render Graph・Forward+の実装例 | 未読 |
| RES-08 | [Unity SRP公式ドキュメント（日本語）](https://docs.unity.com/ja-jp/engine/6000.0/manual/rendering-and-post-processing/render-pipelines/scriptable-render-pipeline-introduction) | R01・R05 | 既知のUnityと独自エンジンの境界を対応付ける | 未読 |
| RES-09 | [Real-Time Rendering Resources](https://www.realtimerendering.com/) | R03〜R07 | 技術比較や理論の追加調査。書籍は必要に応じて | 未読 |
| RES-10 | [LearnOpenGL: Deferred Shading](https://learnopengl.com/Advanced-Lighting/Deferred-Shading) | R04-01 | ForwardとDeferredのパス・G-buffer・制約を比較 | 未読 |
| RES-11 | [Khronos OpenGL Rendering Pipeline Overview](https://wikis.khronos.org/opengl/Rendering_Pipeline_Overview) | R01-03・R01-04 | 頂点処理、クリッピング、ラスタライズ、フラグメントの流れ | 未読 |
| RES-12 | [Microsoft Learn Pipeline Stages](https://learn.microsoft.com/en-us/windows/win32/direct3d10/d3d10-graphics-programming-guide-pipeline-stages) / [Output-Merger Stage](https://learn.microsoft.com/en-us/windows/win32/direct3d11/d3d10-graphics-programming-guide-output-merger-stage) | R01-03・R02 | Direct3Dのステージ、Depth/Stencil、Blend。概念の参考 | 未読 |
| RES-13 | [Khronos Viewing and Transformations](https://wikis.khronos.org/opengl/Viewing_and_Transformations) / [Vertex Post-Processing](https://wikis.khronos.org/opengl/Perspective_Divide) | R01-04・R02-04 | 座標変換・透視除算・ビューポート。旧APIではなく概念を参照（2026-12-17確認） | 未読 |
| RES-14 | [WebGPU Fundamentals: Perspective Projection](https://webgpufundamentals.org/webgpu/lessons/webgpu-perspective-projection.html) / [Cameras](https://webgpufundamentals.org/webgpu/lessons/webgpu-cameras) | R01-04・R02-04 | 投影とカメラの行列・図解・実装例（2026-12-17確認） | 未読 |
| RES-15 | [W3C WebGPU: Coordinate Systems](https://www.w3.org/TR/webgpu/#coordinate-systems) | R01-04・R02 | クリップ座標・NDC・フレームバッファの規約（2026-12-17確認） | 未読 |

新規教材には日付・用途・適用レッスン・参照状態を付ける。APIのバージョンや対応範囲は実装時に公式仕様で再確認する。
