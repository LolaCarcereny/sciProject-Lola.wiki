In this section, forces and moments of the leg articulations are calculated. In this section, it should be mentioned that in the stance phase, unlike the swing phase, the subject's foot is in contact with the ground, resulting in the application of ground reaction forces on it. The example of code provided corresponds to the swing phase even if the procedure is identic. The magnitude of these forces is given by the software. As usual, first, all variables needed are defined. Also, proximal and distal distances are converted into vectors in order to find their x and y components.

 % Tight
 cmp_t_v = PCGt2 - Ph2; % Proximals
 cmp_tx = cmp_t_v(1, :);
 cmp_ty = cmp_t_v(2, :);
 cmd_t_v = Pk2 - PCGt2; % Distals
 cmd_tx = cmd_t_v(1, :);
 cmd_ty = cmd_t_v(2, :);

 % Calf
 cmp_c_v = PCGc2 - Pk2; % Proximals
 cmp_cx = cmp_c_v(1, :);
 cmp_cy = cmp_c_v(2, :);
 cmd_c_v = Pa2 - PCGc2; % Distals
 cmd_cx = cmd_c_v(1, :);
 cmd_cy = cmd_c_v(2, :);

 % Foot
 cmp_f_v = PCGf2 - Pa2; % Proximals
 cmp_fx = cmp_f_v(1, :);
 cmp_fy = cmp_f_v(2, :);

Accelerations are also decomposed in their x and y components.

 A_tx = A_t(1,:);
 A_ty = A_t(2,:);

 A_cx = A_c(1,:);
 A_cy = A_c(2,:);

 A_fx = A_f(1,:);
 A_fy = A_f(2,:);

Finally, forces and moments are calculated based on the Newton's Second Law. In order to better visualize this equations, we represented a schematic with the different forces applied in each segment just like the following one:

![image](https://github.com/LolaCarcereny/sciProject-Lola/assets/132360196/f30fda7c-10dc-466c-a3cd-e39bb9504e7c)

 % Ankle joint x-axis
 F_ax = -(m_f * A_fx)

 % Ankle joint normalized x-axis
 F_ax_n = F_ax/mTB

 % Ankle joint y-axis
 F_ay = m_f *A_fy + W_f

 % Ankle joint normalized y-axis
 F_ay_n = F_ay/mTB

 % Moment ankle
 M_a = -F_ax * cmp_fy - F_ay * cmp_fx + I_f * alpha_a

 % Normalized moment
 M_a_n = M_a/(mTB*dTH)

