```asm
.rdata:00507E8C aMogTangentnorm db 'MoG TangentNormalLayered',0 ; DATA XREF: sub_2B0220+7o
.rdata:00507EA5                 align 4
.rdata:00507EA8 dword_507EA8    dd 64666673h            ; DATA XREF: sub_2B0B50:loc_2B0C11r
.rdata:00507EAC                 db  73h ; s
.rdata:00507EAD                 db  6Dh ; m
.rdata:00507EAE                 db  72h ; r
.rdata:00507EAF                 db  6Eh ; n
.rdata:00507EB0                 db  31h ; 1
.rdata:00507EB1                 db  74h ; t
.rdata:00507EB2                 db  73h ; s
.rdata:00507EB3                 db  63h ; c
.rdata:00507EB4                 db  6Ch ; l
.rdata:00507EB5                 db  63h ; c
.rdata:00507EB6                 db  70h ; p
.rdata:00507EB7                 db  73h ; s
.rdata:00507EB8 dword_507EB8    dd 0                    ; DATA XREF: sub_2B0B50:loc_2B0C01r
.rdata:00507EBC                 align 10h
.rdata:00507EC0                 db    1
.rdata:00507EC1                 db    0
.rdata:00507EC2                 db    0
.rdata:00507EC3                 db    0
.rdata:00507EC4                 db    4
.rdata:00507EC5                 db    0
.rdata:00507EC6                 db    0
.rdata:00507EC7                 db    0
```


```asm
.rdata:00507EC8 aMpNormallayere db 'MP+ NormalLayered',0 ; DATA XREF: sub_2B0F60+Do
.rdata:00507EDA                 align 4
.rdata:00507EDC aSpecularRgb    db 'Specular(RGB)',0    ; DATA XREF: sub_2B0F60+19o
.rdata:00507EDC                                         ; sub_3FA770+73o
.rdata:00507EEA                 align 4
.rdata:00507EEC aSpecularA      db 'Specular(A)',0      ; DATA XREF: sub_2B0F60+40o
.rdata:00507EF8 aSelfIlluminati db 'Self-Illumination',0 ; DATA XREF: sub_2B0F60+AEo
.rdata:00507F0A                 align 4
.rdata:00507F0C aDiffuseRgbMask db 'Diffuse(RGB)Mask(A)',0 ; DATA XREF: sub_2B0F60+EAo
.rdata:00507F0C                                         ; sub_2B1F10+18o ...
.rdata:00507F20 aNormalRg       db 'Normal(RG)',0       ; DATA XREF: sub_2B0F60+13Co
.rdata:00507F20                                         ; sub_2B1F10+B9o ...
.rdata:00507F2B                 align 4
.rdata:00507F2C aOverlayRgbAlph db 'Overlay(RGB)Alpha(A)',0 ; DATA XREF: sub_2B0F60+18Bo
.rdata:00507F2C                                         ; sub_3F5DA0+99o
.rdata:00507F41                 align 4
.rdata:00507F44 aSpecularRgbAlp db 'Specular(RGB)Alpha(A)',0 ; DATA XREF: sub_2B0F60+1D6o
.rdata:00507F5A                 align 4
.rdata:00507F5C aUseOverlayLaye db 'Use overlay layer',0 ; DATA XREF: sub_2B0F60+225o
.rdata:00507F6E                 align 10h
.rdata:00507F70 aSupportsLightm db 'Supports lightmap',0 ; DATA XREF: sub_2B0F60+27Fo
.rdata:00507F70                                         ; sub_3FBF80+842o ...
.rdata:00507F82                 align 4
.rdata:00507F84 aUseSpecularMap db 'Use specular map',0 ; DATA XREF: sub_2B0F60+2D4o
.rdata:00507F95                 align 4
.rdata:00507F98 aNormalUWrap    db 'Normal U Wrap',0    ; DATA XREF: sub_2B0F60+328o
.rdata:00507F98                                         ; sub_3FED20+1B6o
.rdata:00507FA6                 align 4
.rdata:00507FA8 aX2             db 'x 2',0              ; DATA XREF: sub_2B0F60+34Ao
.rdata:00507FA8                                         ; sub_2B0F60+467o ...
.rdata:00507FAC aX4             db 'x 4',0              ; DATA XREF: sub_2B0F60+36Do
.rdata:00507FAC                                         ; sub_2B0F60+48Ao ...
.rdata:00507FB0 aX6             db 'x 6',0              ; DATA XREF: sub_2B0F60+391o
.rdata:00507FB0                                         ; sub_2B0F60+4AEo ...
.rdata:00507FB4 aX8             db 'x 8',0              ; DATA XREF: sub_2B0F60+3B5o
.rdata:00507FB4                                         ; sub_2B0F60+4D2o ...
.rdata:00507FB8 aX12            db 'x 12',0             ; DATA XREF: sub_2B0F60+3D9o
.rdata:00507FB8                                         ; sub_2B0F60+4F6o ...
.rdata:00507FBD                 align 10h
.rdata:00507FC0 aX20            db 'x 20',0             ; DATA XREF: sub_2B0F60+3FDo
.rdata:00507FC0                                         ; sub_2B0F60+51Ao ...
.rdata:00507FC5                 align 4
.rdata:00507FC8 aClamp          db 'Clamp',0            ; DATA XREF: sub_2B0F60+421o
.rdata:00507FC8                                         ; sub_2B0F60+53Eo ...
.rdata:00507FCE                 align 10h
.rdata:00507FD0 aNormalVWrap    db 'Normal V Wrap',0    ; DATA XREF: sub_2B0F60+445o
.rdata:00507FD0                                         ; sub_3FED20+2D4o
.rdata:00507FDE                 align 10h
.rdata:00507FE0 aNormalsRgAreIn db '[Normals](RG) are in tangent space.',0Ah,0
.rdata:00507FE0                                         ; DATA XREF: sub_2B0F60+56Ao
.rdata:00507FE0                                         ; sub_2B1F10+35Bo ...
.rdata:00508005                 align 4
.rdata:00508008 aTheOverlayIsBl db 'The [Overlay] is blended over with the factor of its alpha channe'
.rdata:00508008                                         ; DATA XREF: sub_2B0F60+578o
.rdata:00508008                 db 'l (optional).',0Ah,0
.rdata:00508058 aSpecularAHolds db 'Specular(A) holds self-illumination scale which multiplies with s'
.rdata:00508058                                         ; DATA XREF: sub_2B0F60+589o
.rdata:00508058                 db 'elf-illumination color (which is multiplied with diffuse color).',0Ah
.rdata:00508058                 db 0
.rdata:005080DB                 align 4
.rdata:005080DC aProvideA3rdUvS db 'Provide a 3rd UV Set to support lightmaps (optional).',0Ah,0
.rdata:005080DC                                         ; DATA XREF: sub_2B0F60+597o
.rdata:005080DC                                         ; sub_3FED20+424o
```

```asm
.rdata:00518A48 aMTransparentEn db 'M+ Transparent Env',0 ; DATA XREF: sub_3FE3B0+7o
.rdata:00518A5B                 align 4
.rdata:00518A5C dword_518A5C    dd 64666673h            ; DATA XREF: sub_3FEAC0:loc_3FEB2Fr
.rdata:00518A60                 db  73h ; s
.rdata:00518A61                 db  6Dh ; m
.rdata:00518A62                 db  72h ; r
.rdata:00518A63                 db  6Eh ; n
.rdata:00518A64                 db  6Ch ; l
.rdata:00518A65                 db  63h ; c
.rdata:00518A66                 db  70h ; p
.rdata:00518A67                 db  73h ; s
.rdata:00518A68 dword_518A68    dd 0                    ; DATA XREF: sub_3FEAC0:loc_3FEB20r
.rdata:00518A6C                 db    0
.rdata:00518A6D                 db    0
.rdata:00518A6E                 db    0
.rdata:00518A6F                 db    0
.rdata:00518A70                 db    0
.rdata:00518A71                 db    0
.rdata:00518A72                 db    0
.rdata:00518A73                 db    0
```

```asm
.rdata:00518A74 aMpTransparente db 'MP+ TransparentEnv',0 ; DATA XREF: sub_3FED20+Co
.rdata:00518A87                 align 4
.rdata:00518A88 aSpecularRgbEnv db 'Specular(RGB)Env(A)',0 ; DATA XREF: sub_3FED20+B9o
.rdata:00518A9C aSupportsReflec db 'Supports reflection',0 ; DATA XREF: sub_3FED20+162o
.rdata:00518AB0 aUseDiffuseAlph db 'Use Diffuse Alpha channel to set the opacity strength.',0Ah,0
.rdata:00518AB0                                         ; DATA XREF: sub_3FED20+408o
.rdata:00518AE8 aUseSpecularAlp db 'Use Specular Alpha channel to determinate the reflection strength'
.rdata:00518AE8                                         ; DATA XREF: sub_3FED20+416o
.rdata:00518AE8                 db '.',0Ah,0
```


```asm
.rdata:00517694 aGhostly        db 'Ghostly',0          ; DATA XREF: sub_3E6100+7o
.rdata:0051769C dword_51769C    dd 63737431h            ; DATA XREF: sub_3E6A20:loc_3E6ACCr
.rdata:005176A0                 db  73h ; s
.rdata:005176A1                 db  66h ; f
.rdata:005176A2                 db  66h ; f
.rdata:005176A3                 db  64h ; d
.rdata:005176A4                 db  6Ch ; l
.rdata:005176A5                 db  63h ; c
.rdata:005176A6                 db  70h ; p
.rdata:005176A7                 db  73h ; s
.rdata:005176A8                 db  32h ; 2
.rdata:005176A9                 db  74h ; t
.rdata:005176AA                 db  73h ; s
.rdata:005176AB                 db  63h ; c
.rdata:005176AC dword_5176AC    dd 0                    ; DATA XREF: sub_3E6A20:loc_3E6ABDr
.rdata:005176B0                 db    0
.rdata:005176B1                 db    0
.rdata:005176B2                 db    0
.rdata:005176B3                 db    0
.rdata:005176B4                 db    1
.rdata:005176B5                 db    0
.rdata:005176B6                 db    0
.rdata:005176B7                 db    0
.rdata:005176B8                 db    0
.rdata:005176B9                 db    0
.rdata:005176BA                 db    0
.rdata:005176BB                 db    0
.rdata:005176BC dword_5176BC    dd 64666673h            ; DATA XREF: sub_3E6A20:loc_3E6B50r
.rdata:005176BC                                         ; sub_3FDEE0:loc_3FDF40r
.rdata:005176C0                 db  6Ch ; l
.rdata:005176C1                 db  63h ; c
.rdata:005176C2                 db  70h ; p
.rdata:005176C3                 db  73h ; s
.rdata:005176C4                 db  31h ; 1
.rdata:005176C5                 db  74h ; t
.rdata:005176C6                 db  73h ; s
.rdata:005176C7                 db  63h ; c
.rdata:005176C8 aMpGhostly      db 'MP+ Ghostly',0      ; DATA XREF: sub_3E6EB0+Do
.rdata:005176D4 aLayeraRgba     db 'LayerA(RGBA)',0     ; DATA XREF: sub_3E6EB0+19o
.rdata:005176E1                 align 4
.rdata:005176E4 aLayerbRgba     db 'LayerB(RGBA)',0     ; DATA XREF: sub_3E6EB0+7Ao
.rdata:005176F1                 align 4
.rdata:005176F4 aDepthgradientR db 'DepthGradient(RGBA)',0 ; DATA XREF: sub_3E6EB0+C8o
.rdata:00517708 aVelvetgradient db 'VelvetGradient(RGBA)',0 ; DATA XREF: sub_3E6EB0+116o
.rdata:0051771D                 align 10h
.rdata:00517720 aDepthColor     db 'Depth Color',0      ; DATA XREF: sub_3E6EB0+164o
.rdata:0051772C aLayerColor     db 'Layer Color',0      ; DATA XREF: sub_3E6EB0+18Bo
.rdata:00517738 aVelvetColor    db 'Velvet Color',0     ; DATA XREF: sub_3E6EB0+1B2o
.rdata:00517745                 align 4
.rdata:00517748 aDepthStrength  db 'Depth Strength',0   ; DATA XREF: sub_3E6EB0+1D9o
.rdata:00517757                 align 4
.rdata:00517758 aDepthRange     db 'Depth Range',0      ; DATA XREF: sub_3E6EB0+247o
.rdata:00517764 aLayerStrength  db 'Layer Strength',0   ; DATA XREF: sub_3E6EB0+2BAo
.rdata:00517773                 align 4
.rdata:00517774 aVelvetStrength db 'Velvet Strength',0  ; DATA XREF: sub_3E6EB0+325o
.rdata:00517784 aLayeraUvScale  db 'LayerA UV Scale',0  ; DATA XREF: sub_3E6EB0+390o
.rdata:00517794 aLayerbUvScale  db 'LayerB UV Scale',0  ; DATA XREF: sub_3E6EB0+403o
.rdata:005177A4 aBlendMode      db 'Blend Mode',0       ; DATA XREF: sub_3E6EB0+476o
.rdata:005177A4                                         ; sub_3F65E0+F7o
.rdata:005177AF                 align 10h
.rdata:005177B0 aAdd            db 'Add',0              ; DATA XREF: sub_3E6EB0+498o
.rdata:005177B0                                         ; sub_3F65E0+13Ao
.rdata:005177B4 aSubtract       db 'Subtract',0         ; DATA XREF: sub_3E6EB0+4BBo
.rdata:005177BD                 align 10h
.rdata:005177C0 aBlend          db 'Blend',0            ; DATA XREF: sub_3E6EB0+4DFo
.rdata:005177C0                                         ; sub_3FF7D0+77o ...
.rdata:005177C6                 align 4
.rdata:005177C8 aSolid          db 'Solid',0            ; DATA XREF: sub_3E6EB0+503o
.rdata:005177CE                 align 10h
.rdata:005177D0 aUseLayerb      db 'Use LayerB',0       ; DATA XREF: sub_3E6EB0+527o
.rdata:005177DB                 align 4
.rdata:005177DC aScaleLayeraToS db 'Scale LayerA to Screen',0 ; DATA XREF: sub_3E6EB0+57Fo
.rdata:005177F3                 align 4
.rdata:005177F4 aScaleLayerbToS db 'Scale LayerB to Screen',0 ; DATA XREF: sub_3E6EB0+5D1o
.rdata:0051780B                 align 4
.rdata:0051780C aCompareZEqual  db 'Compare Z Equal',0  ; DATA XREF: sub_3E6EB0+623o
.rdata:0051781C aLayerbIsOption db '[LayerB] is optional. All colors are optional.',0Ah,0
```

```asm
.rdata:00508150 aMSkinlayered   db 'M+ SkinLayered',0   ; DATA XREF: sub_2B1610+7o
.rdata:0050815F                 align 10h
.rdata:00508160 ; int dword_508160[]
.rdata:00508160 dword_508160    dd 64666673h            ; DATA XREF: sub_2B1B10:loc_2B1B7Fr
.rdata:00508164                 db  6Ch ; l
.rdata:00508165                 db  63h ; c
.rdata:00508166                 db  70h ; p
.rdata:00508167                 db  73h ; s
.rdata:00508168                 db  73h ; s
.rdata:00508169                 db  6Dh ; m
.rdata:0050816A                 db  72h ; r
.rdata:0050816B                 db  6Eh ; n
.rdata:0050816C                 db  31h ; 1
.rdata:0050816D                 db  74h ; t
.rdata:0050816E                 db  73h ; s
.rdata:0050816F                 db  63h ; c
.rdata:00508170                 db  32h ; 2
.rdata:00508171                 db  74h ; t
.rdata:00508172                 db  73h ; s
.rdata:00508173                 db  63h ; c
.rdata:00508174 ; int dword_508174[]
.rdata:00508174 dword_508174    dd 0                    ; DATA XREF: sub_2B1B10:loc_2B1B70r
.rdata:00508178                 align 10h
.rdata:00508180                 db    1
.rdata:00508181                 db    0
.rdata:00508182                 db    0
.rdata:00508183                 db    0
.rdata:00508184                 db    2
.rdata:00508185                 db    0
.rdata:00508186                 db    0
.rdata:00508187                 db    0
```

```asm
.rdata:00508188 dword_508188    dd 63737437h            ; DATA XREF: sub_2B1B10:loc_2B1C05r
.rdata:0050818C                 db  36h ; 6
.rdata:0050818D                 db  74h ; t
.rdata:0050818E                 db  73h ; s
.rdata:0050818F                 db  63h ; c
.rdata:00508190                 db  35h ; 5
.rdata:00508191                 db  74h ; t
.rdata:00508192                 db  73h ; s
.rdata:00508193                 db  63h ; c
.rdata:00508194 aMpSkinlayered  db 'MP+ SkinLayered',0  ; DATA XREF: sub_2B1F10+Co
.rdata:005081A4 aTranslucencyRS db 'Translucency(R)Spec(G)',0 ; DATA XREF: sub_2B1F10+6Ao
.rdata:005081BB                 align 4
.rdata:005081BC aOverlayaRgba   db 'OverlayA(RGBA)',0   ; DATA XREF: sub_2B1F10+108o
.rdata:005081CB                 align 4
.rdata:005081CC aOverlaybRgba   db 'OverlayB(RGBA)',0   ; DATA XREF: sub_2B1F10+157o
.rdata:005081DB                 align 4
.rdata:005081DC aTranslucencyNe db 'Translucency Neutral',0 ; DATA XREF: sub_2B1F10+1A6o
.rdata:005081F1                 align 4
.rdata:005081F4 aTranslucencyMe db 'Translucency Melanin',0 ; DATA XREF: sub_2B1F10+1FBo
.rdata:00508209                 align 4
.rdata:0050820C aTranslucencyHe db 'Translucency Hemoglobin',0 ; DATA XREF: sub_2B1F10+250o
.rdata:00508224 aUseOverlayA    db 'Use overlay A',0    ; DATA XREF: sub_2B1F10+2A5o
.rdata:00508232                 align 4
.rdata:00508234 aUseOverlayB    db 'Use overlay B',0    ; DATA XREF: sub_2B1F10+2FFo
.rdata:00508242                 align 8
.rdata:00508248 aOverlayaOverla db 'OverlayA + OverlayB use the UV Channel ',27h,'overlay',27h,' (map#2).',0Ah
.rdata:00508248                                         ; DATA XREF: sub_2B1F10+369o
.rdata:00508248                 db 'Both overlays are blended over with the factor of its alpha chann'
.rdata:00508248                 db 'el.',0Ah,0
```