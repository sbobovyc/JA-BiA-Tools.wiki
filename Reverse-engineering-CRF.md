Models that don't have skeletons:
```
/* Specify buffer layout with type/name pairs, e.g. "float3 position;"
   HLSL Base types: bool, byte, short, int, half, float, double
   HLSL Vector Types: float3, vector<uint,3>, float3x3, matrix<xshort,2,2>
   Modifiers for byte/short/int: s=signed, u=unsigned, x=unsigned hex */

float3 position;
ubyte4 normal;
ubyte4 specular;
ushort2 uv0;
ushort2 uv1;
ubyte4 blendweight;
```

Specular constant (defined in object materials) is passed through pixel shader constant float register 8. Example, USP 45 has a specular constant of (0.170, 0.170, 0.170, 0). Looking at device state at the call to DrawIndexedPrimitive that constant will be in that register.  



```
Vertex shader float constants:
c0 = -0.895	-0.053	-0.443	-633.405
c1 = 0.003	0.992	-0.124	2.008
c2 = 0.446	-0.113	-0.888	-1301.420

c3 = -0.117	0.000	2.340	2943.542
c4 = -3.797	1.701	-0.190	-2779.526
c5 = -0.409	-0.916	-0.020	226.678
c6 = -0.408	-0.913	-0.020	232.955

c10 = -0.408	-0.913	-0.020	232.955

c11 = 0.500, 0.500, 0.500, 0.500
c12 = 0.500, 0.500, 0.500, 0.500

c13 = 1.000	1.000	0.000	0.000
```
Vertex shader for USP 45:
```
    vs_3_0
    // const float c14.xyzq = {2,-1,1,0}
    def c14, 2, -1, 1, 0
    // vertex position in register v0
    dcl_position v0
    // blendweight1 in register v1
    dcl_blendweight1 v1
    // UVs are in v2
    dcl_texcoord v2
    dcl_texcoord1 v3
    // normals are in v4
    dcl_color v4
    dcl_color1 v5
    // output vertex position to o0
    dcl_position o0
    // output diffuse UVs to o1
    dcl_texcoord o1
    // output specular UVs to 02
    dcl_texcoord1 o2.xyz
    dcl_texcoord2 o3.xyz
    dcl_texcoord3 o4.xyz
    dcl_texcoord4 o5.xyz
    dcl_texcoord5 o6.xyz
    dcl_texcoord6 o7
    dcl_texcoord8 o8
    dcl_texcoord9 o9.xy
    // temp0.x = normal.z * 2 - 1 
    // temp0.y = normal.y * 2 - 1
    // temp0.z = normal.x * 2 - 1
    // temp0.w = normal.w * 2 - 1
    mad r0.xyz, v4.zyxw, c14.x, c14.y
    // o6 = temp0 dot product c0
    dp3 o6.x, r0, c0
    dp3 o6.y, r0, c1
    dp3 o6.z, r0, c2
    // temp0.w = 1
    mov r0.w, c14.z
    // temp1.x = position.x * 1 + 0
    // temp1.y = position.y * 1 + 0
    // temp1.z = position.z * 1 + 0
    // temp1.w = position.x * 0 + 1
    mad r1, v0.xyzx, c14.zzzw, c14.wwwz
    // temp0 = temp1 dot product c0
    dp4 r0.x, r1, c0
    dp4 r0.z, r1, c2
    dp4 r0.y, r1, c1
    // output position = temp0 dot product c3
    dp4 o0.x, r0, c3
    dp4 o0.y, r0, c4
    dp4 o0.z, r0, c5
    dp4 o0.w, r0, c6
    dp4 r0.w, r0, c10
    mad_sat r0.w, r0.w, c8.x, c8.y
    mad r1.xyz, v5.zyxw, c14.x, c14.y
    dp3 o4.x, r1, c0
    dp3 o4.y, r1, c1
    dp3 o4.z, r1, c2
    mad r1.xyz, v1.zyxw, c14.x, c14.y
    dp3 o5.x, r1, c0
    dp3 o5.y, r1, c1
    dp3 o5.z, r1, c2
    mad r1.x, r0.y, c8.z, c8.w
    add r1.y, -r0.w, c14.z
    mul_sat r1.x, r1.x, r1.y
    add_sat o8.w, r0.w, -r1.x
    // output texcord1.z = v3.x * 0.5 + 0.5
    // output texcord1.w = v3.y * 0.5 + 0.5
    mad o1.zw, v3.xyxy, c12.xyxy, c12
    // temp1.x = v2.x * 0.5 + 0.5
    // temp1.y = v2.y * 0.5 + 0.5
    mad r1.xy, v2, c11, c11.zwzw
    // output texcoord09.x = temp1.x * 1
    // output texcoord09.y = temp1.y * 1
    mul o9.xy, r1, c13
    // output texcoord01 (UVs) = temp1
    mov o1.xy, r1
    add r1.xyz, r0, -c7
    mov o3.xyz, r0
    dp3 r0.x, r1, r1
    rsq r0.x, r0.x
    mul o2.xyz, r1, r0.x
    mov o7, c14.zzww
    mov o8.xyz, c9

// approximately 38 instruction slots used
```