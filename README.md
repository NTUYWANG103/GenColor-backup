# Data Prepare

1. Remove duplicate images
2. Remove corrupted images
3. Get High resolution images
4. Query through colorfulness and QAlign
4. Move files to new directory




```
accelerate launch train_controlnet.py \
 --pretrained_model_name_or_path="stabilityai/stable-diffusion-2-1-base" \
 --output_dir="experiments/highpass_normalize" \
 --train_data_dir=data/imagenet/images_hp_normalize/data \
 --conditioning_image_column=img_hint \
 --image_column=img \
 --caption_column=caption \
 --resolution=512 \
 --learning_rate=1e-5 \
 --validation_image "data/imagenet/images_hp_normalize/visual/img_hint/ILSVRC2012_val_00000001.JPEG" "data/imagenet/images_hp_normalize/visual/img_hint/ILSVRC2012_val_00000002.JPEG" "data/imagenet/images_hp_normalize/visual/img_hint/ILSVRC2012_val_00000003.JPEG" "data/imagenet/images_hp_normalize/visual/img_hint/ILSVRC2012_val_00000004.JPEG" "data/imagenet/images_hp_normalize/visual/img_hint/ILSVRC2012_val_00000005.JPEG" \
 --validation_prompt "there is a snake that is laying on the sand on the beach" "skiers posing for a picture on a snowy mountain top" "arafed dog sitting on the sidewalk in front of a brick wall" "there is a bowl of soup with a spoon in it" "there is a baby sleeping in a bed with stuffed animals" \
 --train_batch_size=4 \
 --num_train_epochs=300 \
 --tracker_project_name="controlnet" \
 --checkpointing_steps=10000 \
 --validation_steps=500 \
 --report_to wandb 
```

python tools/build_dataset/query_highquality_img.py -j data/ARTISAN/highres_metric.json -i data/ARTISAN/highres_images -s data/ARTISAN/highres_highquality_images -m qalign colorfulness -t 5 40 -a true false


```
CUDA_VISIBLE_DEVICES=6 python training/sd21/train_controlnet.py \
 --pretrained_model_name_or_path="stabilityai/stable-diffusion-2-1-base" \
 --output_dir="experiments/GenColor_SD21" \
 --resolution=512 \
 --learning_rate=1e-5 \
 --train_batch_size=16 \
 --num_train_epochs=300 \
 --tracker_project_name="GenColor_SD21" \
 --checkpointing_steps=10000 \
 --report_to wandb \
 --validation_steps=1000 \
 --validation_image "/home/wangyuxi/codes/GenColor/data/free_raw_720P/image/- credit_signatureedits.com - DSC01658.ARW.png" \
 --validation_prompt "A serene photograph of a man fishing from a small wooden boat on a calm lake, surrounded by lush green trees and a distant bridge, creating a peaceful, natural setting."
```# GenColor-backup
