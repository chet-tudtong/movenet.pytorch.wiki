Clone the repo

    git clone https://github.com/chet-tudtong/movenet.pytorch.git


ในตัวอย่างที่สำหรับ pose detection ที่เราเตรียมไว้ใน [KidBright-pose](https://github.com/chet-tudtong/kidbright-pose.git) นั้น ต้องการ 3 files คือ
1. model_int8.bin
2. model_int8.param
3. center_weight.bin


ในตัวอย่างนี้จะใช้ model ที่ผ่านการ train มาแล้ว (./output/e118_valacc0.79805.pth) และใช้ ./lib/data/center_weight_origin.npy
แต่เนื่องจากทั้งสอง files ยังไม่อยู่ใน format ที่สามารถใช้กับ KidBright ได้ จะต้อง convert เสียก่อนดังนี้

# 1. model
เราจะเปลี่ยน "e118_valacc0.79805.pth" ให้เป็น "model_awnn.bin" และ "model_awnn.param"
โดยมีขั้นตอนดังนี้

## 1. Convert to onnx
    python3 pth2onnx.py

เป็นการ convert ./output/e118_valacc0.79805.pth ให้เป็น ./output/poss.onnx

## 2. Convert onnx to awnn
ในการ convert to awnn นั้นเราต้องใช้ online tool ที่ [MaixHUB](https://maixhub.com/toolbox)
ถ้า convert สำเร็จ เราจะได้ zip file ซึ่งข้างในจะมี 
- info.json
- model_awnn.mud
- model_awnn.bin
- model_awnn.param


ซึ่งเราจะใช้แค่ model_awnn.bin และ model_awnn.param

# 2. center_weight.bin
    python3 npy2bin.py

โดยที่ npy2bin.py จะเปลี่ยน ./lib/data/center_weight_origin.npy ให้เป็น ./lib/data/center_weight.bin



