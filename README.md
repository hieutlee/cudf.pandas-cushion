# cudf.pandas-cushion
A cushion for our fall when using cuDF with limited VRAM



Project: cushion
Goal: Prevent GPU memory crashes with graceful degradation

Core features:
1. Pre-load memory estimation
2. Warning before crash
3. Auto-fallback: VRAM → RAM → chunked processing
4. (Stretch) RAM → SSD spilling

Inspiration: cudf.set_option('spill', True) only does VRAM → RAM
Gap: No RAM → SSD, no warnings, crashes are hard since usually involve a hard reset 

