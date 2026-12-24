# General Linear Model

> [!NOTE]
>
> **Coming soon**
>
> This page is currently under construction. The `glm` module provides a general linear model implementation for stimulus-evoked and task-based fUSI analysis.
>
> **First-level analysis:**
>
> - [`FirstLevelModel`](<https://confusius.tools/0.11.2/api/glm/index.md#confusius.glm.FirstLevelModel> "<span class=\"doc doc-object-name doc-class-name\">FirstLevelModel</span>"): Estimate a first-level GLM from fUSI data.
> - [`make_first_level_design_matrix`](<https://confusius.tools/0.11.2/api/glm/index.md#confusius.glm.make_first_level_design_matrix> "<span class=\"doc doc-object-name doc-function-name\">make_first_level_design_matrix</span>"): Create a design matrix from stimulus onset times and timing parameters.
>
> **Second-level analysis:**
>
> - [`SecondLevelModel`](<https://confusius.tools/0.11.2/api/glm/index.md#confusius.glm.SecondLevelModel> "<span class=\"doc doc-object-name doc-class-name\">SecondLevelModel</span>"): Estimate a second-level (group) GLM.
> - [`make_second_level_design_matrix`](<https://confusius.tools/0.11.2/api/glm/index.md#confusius.glm.make_second_level_design_matrix> "<span class=\"doc doc-object-name doc-function-name\">make_second_level_design_matrix</span>"): Create a design matrix for group analysis.
>
> **Contrasts:**
>
> - [`Contrast`](<https://confusius.tools/0.11.2/api/glm/index.md#confusius.glm.Contrast> "<span class=\"doc doc-object-name doc-class-name\">Contrast</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-dataclass\"><code>dataclass</code></small>   </span>"): Define and compute contrasts for statistical inference.
>
> **HRF models:**
>
> - [`gamma_difference_hrf`](<https://confusius.tools/0.11.2/api/glm/index.md#confusius.glm.gamma_difference_hrf> "<span class=\"doc doc-object-name doc-function-name\">gamma_difference_hrf</span>"): Base double-gamma HRF model with customizable parameters.
> - [`glover_hrf`](<https://confusius.tools/0.11.2/api/glm/index.md#confusius.glm.glover_hrf> "<span class=\"doc doc-object-name doc-function-name\">glover_hrf</span>"): Glover canonical HRF.
> - [`spm_hrf`](<https://confusius.tools/0.11.2/api/glm/index.md#confusius.glm.spm_hrf> "<span class=\"doc doc-object-name doc-function-name\">spm_hrf</span>"): SPM canonical HRF.
> - [`gamma_hrf`](<https://confusius.tools/0.11.2/api/glm/index.md#confusius.glm.gamma_hrf> "<span class=\"doc doc-object-name doc-function-name\">gamma_hrf</span>"): Single-gamma HRF without undershoot (suitable for fUSI).
> - [`inverse_gamma_hrf`](<https://confusius.tools/0.11.2/api/glm/index.md#confusius.glm.inverse_gamma_hrf> "<span class=\"doc doc-object-name doc-function-name\">inverse_gamma_hrf</span>"): Inverse gamma HRF model.
> - [`verhoef2025_hrf`](<https://confusius.tools/0.11.2/api/glm/index.md#confusius.glm.verhoef2025_hrf> "<span class=\"doc doc-object-name doc-function-name\">verhoef2025_hrf</span>"): Human fUSI HRF preset (Verhoef et al., 2025).
> - [`claron2021_hrf`](<https://confusius.tools/0.11.2/api/glm/index.md#confusius.glm.claron2021_hrf> "<span class=\"doc doc-object-name doc-function-name\">claron2021_hrf</span>"): Rodent spinal cord fUSI HRF preset (Claron et al., 2021).
>
> Please refer to the [API Reference](<https://confusius.tools/0.11.2/api/glm/index.md>) for more information.
