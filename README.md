# Krea 2 character sheet for ComfyUI

Give it one picture of a character. It makes one sheet with four views:
face close-up, front, side and back.

The workflow and the custom nodes it needs are in this repo.
All other nodes are built into ComfyUI.

## Install

1. Update ComfyUI to a version that supports Krea 2.
2. Copy `custom_nodes/comfyui-krea2edit` into `ComfyUI/custom_nodes/`.
   Skip this step if you already have that node pack (version 2.0.0 or newer).
3. Download the four models below into `ComfyUI/models/`.
4. Restart ComfyUI.
5. Drag `workflow/Krea 2 character sheet.json` onto the ComfyUI window.

## Models

| file | folder | size |
|---|---|---|
| [krea2_turbo_fp8_scaled][m1] | `diffusion_models` | 13.1 GB |
| [qwen3vl_4b_fp8_scaled][m2] | `text_encoders` | 5.2 GB |
| [qwen_image_vae][m3] | `vae` | 0.25 GB |
| [QuadView_krea2_v1][m4] | `loras` | 0.9 GB |

[m1]: https://huggingface.co/Comfy-Org/Krea-2/resolve/main/diffusion_models/krea2_turbo_fp8_scaled.safetensors
[m2]: https://huggingface.co/Comfy-Org/Krea-2/resolve/main/text_encoders/qwen3vl_4b_fp8_scaled.safetensors
[m3]: https://huggingface.co/Comfy-Org/Krea-2/resolve/main/vae/qwen_image_vae.safetensors
[m4]: https://huggingface.co/Alissonerdx/CharacterSheet/resolve/main/QuadView_krea2_v1.safetensors

The models are not in this repo. They have their own licenses.
Krea 2 uses the [Krea 2 Community License](https://huggingface.co/krea/Krea-2-Turbo/blob/main/LICENSE.pdf).

## Use

1. Load your picture in **1. YOUR CHARACTER PICTURE**. Full body works best.
2. Keep the prompt. To set the clothes, add them at the end,
   for example: `wearing a red raincoat and yellow boots`.
3. Press **Run**. The sheet is saved as `character_sheet_...` in the output folder.
4. Not happy? Run again. Each run uses a new seed.

If the sheet does not look enough like your character, raise `ref_boost`
in **Keep the character** a little, for example to 1.2.

The LoRA was trained mostly on human characters.
Cartoon and anime characters can work, but are less steady.

## Credits

- Workflow: based on **Krea 2 Quad View** by JunkunStudio.
  Changes: built-in resize node, new layout, faster picture encoding.
- Nodes: [comfyui-krea2edit](https://github.com/lbouaraba/comfyui-krea2edit)
  v2.0.0 by lbouaraba, Apache License 2.0. The code is not changed.
  The license is in its folder.
- LoRA: **Character Sheets** by NRDX
  ([Hugging Face](https://huggingface.co/Alissonerdx/CharacterSheet)).
- Model: Krea 2 Turbo by Krea.
