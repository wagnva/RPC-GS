
<div align="center">

<h1 align="center"><img src="./assets/Logo.png" align="top" width="38" height="38" />&nbsp&nbsp&nbspRPC-GS: Gaussian Splatting with native RPC Rendering for Satellite Imagery [NeurIPS 2026]</h1>

[![arXiv](https://img.shields.io/badge/arXiv-2606.06690-b31b1b)](https://arxiv.org/abs/2606.06690v2)
[![Paper](https://img.shields.io/badge/Paper-PDF-red)](https://arxiv.org/pdf/2606.06690v2)
[![Poster](https://img.shields.io/badge/Poster-PDF-orange)](assets/RPC_GS_Poster.pdf)


**Valentin Wagner** ·
**Sebastian Bullinger** ·
**Christoph Bodensteiner** ·
**Michael Arens** 
<br>
*Fraunhofer Institute of Optronics, System Technologies and Image Exploitation IOSB*

<img src="assets/RPC_GS_Poster.png" width="100%" alt="Method overview">

</div>
<br>

>We present RPC-GS, the first Gaussian Splatting framework for satellite imagery that operates natively with Rational Polynomial Camera (RPC) models. The RPC model is the de facto standard for representing the complex imaging geometry of modern pushbroom satellite sensors. To simplify rendering, prior satellite Gaussian Splatting methods replace the RPC model with perspective or affine camera approximations, leading to geometric errors during reconstruction. RPC-GS avoids these approximations by projecting Gaussian means and covariances directly through the RPC model during the splatting process. We embed the RPC model in a chain of carefully selected geo-coordinate transformations representing a mapping from splatting-suitable scene coordinates to image coordinates. To map the Gaussian covariance matrices, we derive a numerically robust Jacobian-based covariance projection for the (partially nonlinear) coordinate transformations. Since RPCs lack an explicit notion of camera depth, we integrate a metric ray-based depth formulation. We benchmark RPC, perspective, and affine camera models in a unified framework, with our native RPC renderer achieving the lowest reconstruction error on leading satellite benchmark datasets, improving mean altitude error over perspective and affine approximations by 34.3% and 13.5% on DFC2019, and by 5.0% and 1.2% on IARPA2016. 

## Code & Data

> [!NOTE]
> **Code release in progress.** We are currently preparing the
> official implementation of RPC-GS for public release. Stay tuned!