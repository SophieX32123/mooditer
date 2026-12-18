# License scope

The root ISC LICENSE follows the existing package.json and package-lock.json license designation. It applies to project-owned code and documentation only. It does not grant rights the contributors do not own or replace upstream terms.

The notices in licenses/ govern third-party software and copied data. In particular src/vader.js is a port of vaderSentiment and src/vader-data.json contains upstream data: preserve licenses/vaderSentiment.txt with redistribution. Package dependency licenses remain applicable even though npm downloads them.

## Source preview and complete release

The repository source tree omits runtime model assets and private reference texts. The complete [experimental release](https://github.com/SophieX32123/mooditer/releases/tag/v0.1.0-preview.1) includes the runtime models needed to install and use Mooditer.

The upstream GoEmotions model card declares MIT. On 2026-12-17, the project owner confirmed permission to distribute the four supplied LightGBM regressors in the Mooditer release. This confirms distribution permission for this release; it does not assert an additional open-source license for the weights or grant rights in their training data. See licenses/MODEL_DISTRIBUTION.md inside the complete installation ZIP.

Private research data and validation texts remain excluded from both the public source and the installation package. Research data are not licensed here.

Contributor attribution and third-party terms remain applicable. Publishing the repository does not assert ownership of another contributor’s work.
