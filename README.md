# IIR-FILTER-DESIGN

# EXP 3 B: DESIGN OF LOW PASS CHEBYSHEV IIR FILTER USING BILINEAR TRANSFORMATION

# AIM: 

# To a design of low pass Chebyshev IIR filter using Bilinear Transformation.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
clc; clear; close;

// Input specifications wp = input('Enter the pass band frequency (Radians) = '); ws = input('Enter the stop band frequency (Radians) = '); alphap = input('Enter the pass band attenuation (dB) = '); alphas = input('Enter the stop band attenuation (dB) = '); T = input('Enter the value of sampling time = ');

// Pre-warping using Bilinear Transformation omegap = (2/T)*tan(wp/2); disp(omegap, 'omegap = ');

omegas = (2/T)*tan(ws/2); disp(omegas, 'omegas = ');

// Order of the filter N = acosh(sqrt(((10^(0.1alphas))-1)/((10^(0.1alphap))-1))) / acosh(omegas/omegap);

disp(N, 'N = ');

N = ceil(N); disp(N, 'Round off value of N = ');

// Cut-off frequency omegac = omegap / (((10^(0.1alphap))-1)^(1/(2N)));

disp(omegac, 'omegac = ');

// Calculation of Epsilon Epsilon = sqrt((10^(0.1*alphap))-1); disp(Epsilon, 'Epsilon = ');

// Poles and Gain [pols, gn] = zpch1(N, Epsilon, omegap);

disp(gn, 'Gain = '); disp(pols, 'Poles = ');

// Analog Low Pass Chebyshev Filter Transfer Function hs = poly(gn, 's', 'coeff') / real(poly(pols, 's'));

disp(hs, 'Analog Low Pass Chebyshev Filter Transfer Function = ');

// Bilinear Transformation z = poly(0, 'z');

Hz = horner(hs, (2/T)*((z-1)/(z+1)));

disp(Hz, 'Digital LPF Transfer Function H(Z) = ');

// Frequency Response HW = frmag(Hz, 512);

// Plot Frequency Response w = 0:%pi/511:%pi;

plot(w/%pi, abs(HW));

xlabel('Normalized Digital Frequency (w)'); ylabel('Magnitude'); title('Frequency Response of Chebyshev IIR LPF');

# CALCULATION :
<img width="941" height="1599" alt="image" src="https://github.com/user-attachments/assets/0753cc60-e58d-4657-84ef-d34dd0a6d8ce" />
<img width="945" height="1599" alt="image" src="https://github.com/user-attachments/assets/6a1fc030-94fc-4474-ab6f-44fc5efdbbc4" />
<img width="816" height="1600" alt="image" src="https://github.com/user-attachments/assets/a9c28428-3ec0-4bd0-8908-e2fdb231f5df" />
<img width="979" height="1600" alt="image" src="https://github.com/user-attachments/assets/3ad0789b-3475-435b-98ec-5dce33c322ed" />



# OUTPUT: 
<img width="1051" height="1599" alt="image" src="https://github.com/user-attachments/assets/6aed7ed9-7bb2-47c0-8493-76c21d77ca00" />



# RESULT: 
Thus design of Chebyshev Low pass IIR filter waveforms were plotted and output was
verified.
