Aircraft Longitudinal Stability Analysis (Cessna 172)

This project explores the short-period longitudinal dynamics of a Cessna 172 using classical control theory and Python.

Last semester I was introduced to Flight Mechanics, and while Control Systems is not yet part of my formal curriculum, I wanted to understand how aircraft pitch stability is actually analyzed and improved. This project is a result of that curiosity.

Project Overview

The aircraft pitch dynamics are modeled using a second-order transfer function representing the short-period mode:

This model is based on a linearized approximation about steady, level flight.

The focus of this work is to:

Analyze system stability using pole locations

Extract natural frequency (ωₙ) and damping ratio (ζ)

Study time-domain response (step response)

Examine frequency response (Bode plot)

Observe pole movement using root locus

Implement proportional feedback control

Stability Analysis

From the denominator:

s² + 8.331s + 37.22

The extracted modal parameters are:

Natural Frequency (ωₙ) ≈ 6.10 rad/s

Damping Ratio (ζ) ≈ 0.68

The poles lie in the left-half plane, indicating asymptotic stability.

This helped me connect theoretical concepts like damping ratio and pole location to actual aircraft pitch behavior.

Control Implementation

A proportional feedback controller (K = 2) was implemented to observe how feedback modifies system response.

Closed-loop behavior shows:

Reduced rise time

Increased bandwidth

Possible increase in overshoot

This demonstrates why practical aircraft systems use more advanced control strategies beyond simple proportional control.

Tools Used

Python

control systems library

numpy

matplotlib

What I Learned

This project helped me understand:

How transfer functions represent physical aircraft dynamics

How damping ratio affects oscillatory behavior

How pole location determines stability

How feedback alters transient response

Although this is a simplified short-period model, it gave me a strong foundation in aircraft stability analysis and motivated me to explore state-space methods and advanced control techniques next.
