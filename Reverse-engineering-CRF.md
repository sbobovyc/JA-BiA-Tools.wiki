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