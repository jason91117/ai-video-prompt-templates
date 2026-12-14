# ai-video-prompt-templates

Field-tested prompt templates for AI video: character-anchored scenes,
city promo films, and landmark shots that must match real places.
实测过的 AI 视频提示词母版：人物锚定场景、城市宣传片、
以及必须对得上实物的地标镜头。

## Core method / 核心方法

1. **Measure first / 先量硬数** — aspect ratio, duration, cut points, beats.
   先量画幅、秒数、切点、节拍，再写提示词。
2. **Anchor with reference images / 参考图锚定** — landmarks and faces
   need a real reference image; text-only generation drifts.
   地标与人脸必须用实拍参考图锚定，纯文字生成必漂移。
3. **Translate adjectives into camera instructions / 抽象词翻译成相机指令** —
   "cinematic / 唯美 / 高级感" mean nothing to a model. Write focal length,
   light direction, color temperature, push-in amount, and what must move.
   「唯美/高级感」模型听不懂；要写焦距、光线方向、色温、推近幅度、什么在动。
4. **Verify by frame grabs / 抽帧验收** — grab 0s/mid/end frames and compare
   against the reference before accepting a shot.
   抽首/中/尾帧与参考图并排核对，不过不交。

## Templates / 母版

| File | Scene / 场景 |
|---|---|
| `templates/jiangnan-garden-rain.md` | Character stroll in a rainy Suzhou garden, 30s / 江南园林雨中漫步 30 秒 |
| `templates/henan-city-promo.md` | 11-shot province promo film / 河南宣传片 11 镜 |
| `templates/landmark-anchor.md` | Landmark image-to-video anchoring / 地标图生视频锚定 |
| `docs/adjective-translation.md` | Adjective → camera instruction table / 抽象词翻译对照表 |

## License

MIT. See [LICENSE](LICENSE). Prompts are original; adapt freely with attribution.
提示词为原创整理，可自由改编，保留出处即可。
