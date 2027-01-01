# Pen-Assets
Assets of Penç

PENÇ ASSET PACK - USAGE NOTE
Vecihi Games

1) WHAT'S IN THE PACK?
  motif-sheet.png    1024x1024, transparent, 256x256 cells (9 motifs)
  ui-sheet.png       1024x1024, transparent, interface pieces
  motif-sheet.json   x, y, width and height of each motif
  ui-sheet.json      coordinates of the interface pieces
  tek/               each piece as a separate PNG ("tek" means single)
  godot/             ready-made AtlasTexture (.tres) files

2) MOTIF ORDER (left to right, top to bottom)
  0 penc-mavi   (blue penç rosette)
  1 hatayi      (hatayi blossom)
  2 lale        (tulip)
  3 penc-yesil  (green penç rosette)
  4 bulut       (cloud)
  5 karanfil    (carnation)
  6 sumbul      (hyacinth)
  7 gul         (rose)
  8 joker       (matches every motif)

3) INTERFACE PIECES
  penc               large central medallion (512x512)
  cerceve-atici      launcher frame
  cerceve-degistir   "Swap" button
  ses-acik           sound button, on
  ses-kapali         sound button, off
  cini-kenar         side border strip (96x512)

4) GODOT 4
  a. Copy the "penc" folder to your project root without renaming it (res://penc/).
  b. Add a Sprite2D and drag penc/godot/lale.tres onto its Texture field.
  c. To change it in code:
       $Sprite2D.texture = load("res://penc/godot/gul.tres")
  If the folder is somewhere else, the paths inside the .tres files won't be found.

5) UNITY
  a. Drag motif-sheet.png into Assets.
  b. Inspector: Texture Type = Sprite (2D and UI), Sprite Mode = Multiple, Apply.
  c. Sprite Editor > Slice > Grid By Cell Size, 256 x 256, Pivot Center > Slice > Apply.
     Slices 0-8 follow the motif order above.
  d. Drag a slice into the Scene or onto Sprite Renderer > Sprite.
  e. For ui-sheet.png use Slice Type = Automatic, or take the PNGs in tek/.
  If Sprite Editor won't open: Package Manager > install "2D Sprite".

6) TIPS
  - If sprites shimmer at small sizes, turn on mipmaps.
  - If colors look dull or blurry, turn off compression
    (Unity: Compression = None, Godot: Import > Compress Mode = Lossless).
