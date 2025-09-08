# Inference Guide

1. **Perform Classification**
   ```bash
   yolo detect predict model=runs/classify/yolov8_fallsafe_detection/weights/best.pt source="path/image.jpg" save=True
   ```

2. **Real-Time Classification via Camera**
   ```bash
   yolo detect predict model=runs/classify/yolov8_fallsafe_detection/weights/best.pt source="0" save=True conf=0.5 show=True save_txt=True line_thickness=1
   ```

> [!NOTE]
> After Completion, process to Usage section to run the Program using the trained models.