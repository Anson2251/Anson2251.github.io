---
title: "Door, Hinge, and Rotational Motion"
published: 2026-12-16
description: "Why rotational motion isn't a separate set of laws—how pushing a door leads to torque, moment of inertia, and a one-to-one map from linear mechanics."
tags: ["Mechanics", "Physics", "Yapping"]
category: "Physics"
lang: en
---

## Obvious differentiations

Starting from the arc length equation:

$$
x = r\theta
$$

where $x$ is the arc length, $r$ is the radius, and $\theta$ is the angle in radians. If $x$ and $\theta$ are functions of time $t$ with a fixed radius $r$, we can relate tangential displacement to angular displacement:

$$
x(t) = r\theta(t)
$$

Differentiate with respect to time (where a dot denotes a time derivative, $\frac{d}{dt}$):

$$
\dot{x}(t) = r\dot{\theta}(t)
$$

This relates tangential velocity to angular velocity. Differentiating again gives:

$$
\ddot{x}(t) = r\ddot{\theta}(t)
$$

which relates tangential acceleration to angular acceleration.

For simplicity, we can use these symbols for the tangential and angular quantities:

$$
\begin{align}
x &:= x(t) & \theta &:= \theta(t) \\
v &:= \dot x(t) & \omega &:= \dot \theta(t) \\
a &:= \ddot x(t) & \alpha &:= \ddot \theta(t)
\end{align}
$$

I call the left column tangential space and the right column angular space (these are not formal definitions, just names for convenience).

## Newton's laws always apply

Can we apply $F = ma$ to get something similar in angular space? In tangential space, we can represent the translational motion of an entire object as a single point particle (with no volume or rotation) sitting at its centre of mass. That does not work the same way for rotation.

Think about how you open a door. It is nearly impossible to move the door if you push right on the hinge, while pushing at the far edge takes the least effort. Between those two cases, the mass of the door is the same, yet the force you need changes.

Why?

It helps to remember that mass is defined by how much an object resists a change in velocity. In the first case, the door's effective "mass" against rotation is huge, so you can barely move it. In the second case, that effective "mass" feels much smaller. From this idea, can we work out a version of "mass" for angular space that stays constant for a given object and pivot?

Recall how you find the centre of mass in linear motion (or tangential space):

$$
Mx = \sum_i m_i x_i
$$

where $m_i$ is the mass of the $i$-th particle, $x_i$ is its position from the origin, $M = \sum_i m_i$ is the total mass, and $x$ is the position of the centre of mass.

Why does this work? Because every particle resists linear motion in the same way: two particles of equal mass resist acceleration equally, regardless of where they sit. That gives a total mass $M$ and a single position $x$ that describe the whole object as one equivalent particle.

We cannot do that in angular space because position relative to the pivot matters. What can bridge these two spaces? Torque, which you probably learned in middle school or felt directly in the door example:

$$
\vec{\tau} = \vec{d} \times \vec{F}, \qquad \tau = \|\vec{d}\| \, \|\vec{F}\| \sin\theta
$$

where $\vec{\tau}$ is the torque, $\vec{d}$ is the displacement (lever arm) vector from the pivot to the point where the force is applied, $\vec{F}$ is the force vector, and $\theta$ is the angle between $\vec{d}$ and $\vec{F}$. We can still sum over all the particles:

$$
\sum \tau_i = \sum \|\vec{d}_i\| \, \|\vec{F}_i\| \sin\theta_i
$$

If we map $m = F/a$ from linear motion into angular space, our new "mass" $I$ should satisfy:

$$
I = \frac{\tau}{\alpha}
$$

Using polar coordinates, we only care about the tangential component of $F$ ($\sin\theta = 1$, $\|\vec{d}\| = r$), because any radial component points along $\vec{d}$ ($\sin\theta = 0$) and has no rotational effect. This simplifies the sum to:

$$
\sum \tau = \sum F r = \sum m a r
$$

Since Newton's second law still applies and we want the effective "mass" in angular space, divide both sides by $\alpha$ (with $\alpha = a/r$):

$$
I = \sum \frac{m a r}{\alpha} = \sum \frac{m a r}{a/r} = \sum m r^2
$$

For a single particle at distance $r$ from the axis,

$$
I = mr^2
$$

Because this quantity resists changes in a particle's angular velocity (or angular momentum) and stays constant for a rigid body about a fixed axis, we use it as our definition of the moment of inertia $I$:

$$
I := \sum_i m_i r_i^2
$$

where $m_i$ is the mass of the $i$-th particle and $r_i$ is its perpendicular distance from the axis of rotation.

Once we have that "mass", we can translate the tools we already use in linear motion into angular space.

## Some magic

First, we need to find the moment of inertia of an object. The idea is just like finding the centre of mass, except we use the smooth version of a sum: integration.

Let's start with a uniform ring of mass $M$ and radius $R$. Its linear mass density is $\lambda = \frac{M}{2\pi R}$, so:

$$
\begin{align}
\lambda &= \frac{M}{2\pi R} \\
I(R) &= \int_0^{2\pi} (\lambda R) R^2 \, d\theta = \left[\lambda R^3 \theta \right]_0^{2\pi} = 2\pi \lambda R^3 = MR^2
\end{align}
$$

Now for a solid disk (or cylinder of mass $M$, radius $R$, and height $H$). Integrating in cylindrical coordinates $(r, \theta, h)$, where $r$ is the radial distance from the central axis, $\theta$ is the angle, $h$ is the height, and $\rho$ is the volumetric mass density:

$$
\begin{align}
\rho &= \frac{M}{\pi R^2 H} \\
I(R, H) &= \int_0^H \int_0^R \int_0^{2\pi} \rho r^2 \, r \, d\theta \, dr \, dh \\
&= \int_0^H \int_0^R 2\pi \rho r^3 \, dr \, dh \\
&= \int_0^H \frac{1}{2}\pi \rho R^4 \, dh \\
&= \frac{1}{2}\pi \rho R^4 H \\
&= \frac{1}{2}MR^2
\end{align}
$$

You can find the moment of inertia of any shape the same way: first find the mass per unit length, area, or volume, then integrate $r^2 \, dm$ over the object, where $dm$ is the infinitesimal mass element at distance $r$ from the rotation axis.

## Moment of inertia of the door

Now we can use the same method on the door from the start of this post. Model the door as a uniform thin rectangular plate of mass $M$, width $W$ (measured from the hinge at $x = 0$ to the far edge at $x = W$), and height $H$ (along the hinge axis, $y \in [0, H]$). Here we neglect the door's thickness, so every point at horizontal coordinate $x$ sits at distance $r = x$ from the hinge axis.

Its surface mass density (mass per unit area) is $\sigma = \frac{M}{WH}$, so $dm = \sigma \, dx \, dy$:

$$
\begin{align}
\sigma &= \frac{M}{WH} \\
I_{\text{door}} &= \int_0^H \int_0^W \sigma x^2 \, dx \, dy \\
&= \sigma H \left[ \frac{x^3}{3} \right]_0^W \\
&= \left(\frac{M}{WH}\right) H \cdot \frac{W^3}{3} \\
&= \frac{1}{3}MW^2
\end{align}
$$

Notice that $H$ cancels out, because stretching a door vertically keeps every piece at the same distance $x$ from the hinge. Notice also that $I_{\text{door}} = \frac{1}{3}MW^2$ is a fixed property of the door and its hinge. If you push perpendicularly with force $F$ at distance $d$ from the hinge ($\tau = Fd$), the angular acceleration is:

$$
\alpha = \frac{\tau}{I_{\text{door}}} = \frac{3Fd}{MW^2}
$$

At the hinge ($d = 0$), $\alpha = 0$ no matter how hard you push. At the far edge ($d = W$), $d$ is as large as it can be, giving the most angular acceleration for the least force.

From there, the rest of the equations follow the same pattern as linear motion. From the work done to accelerate a body from $0$ to angular velocity $\omega$, we get rotational kinetic energy $\mathrm{KE}$:

$$
\mathrm{KE} = \frac{1}{2}I\omega^2
$$

Newton's second law in angular space:

$$
\vec{\tau} = \vec{d} \times \vec{F} = I\vec{\alpha}
$$

where $\vec{\alpha}$ is the angular acceleration vector along the rotation axis. And angular momentum $\vec{L}$:

$$
\vec{L} = I\vec{\omega}
$$

where $\vec{\omega}$ is the angular velocity vector.

Later you will see problems that mix linear and rotational motion. Just remember that the conditions for both must hold at the same time: conservation of linear momentum requires no net external force, conservation of angular momentum requires no net external torque, and a stationary object needs both net force and net torque to be zero.

With the moment of inertia $I$, linear mechanics maps one-to-one into angular space:

| **Tangential (Linear) Space** | **Angular Space** |
| --- | --- |
| Position $x$ | Angle $\theta$ |
| Velocity $v = \dot{x}$ | Angular velocity $\omega = \dot{\theta}$ |
| Acceleration $a = \ddot{x}$ | Angular acceleration $\alpha = \ddot{\theta}$ |
| Mass $m$ | Moment of inertia $I = \sum mr^2$ |
| Force $F = ma$ | Torque $\tau = I\alpha$ |
| Momentum $p = mv$ | Angular momentum $L = I\omega$ |
| Kinetic Energy $\frac{1}{2}mv^2$ | Rotational Kinetic Energy $\frac{1}{2}I\omega^2$ |

Going back to the door: the door's mass never changed, and the laws of physics didn't either. What changed was how that mass was distributed relative to the hinge. Once you account for that geometry with $I$, rotation works just like linear mechanics.

*(Of course, this scalar $I$ assumes the axis of rotation is fixed. Once an object is free to tumble in 3D space, $I$ becomes a $3\times 3$ matrix, the inertia tensor. That's a story for another post.)*
