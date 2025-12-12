%% Sampling with rejection
clear all;
close all;
clc;

%%
Nr = 100;
vector_probability = [];
s = [];
for j = 1:Nr
    N = 10000; % number of selections in the sample
    a = []; b = []; e = []; d = []; f = [];
    p_a = 0.7; % probability that A will be positive
    s1 = 0; % number of selections where is f+
    for i = 1:N
        % sampling of a
        pom = rand();
        if (pom<p_a)
            a1 = 1; % symbol for a+
        else
            a1 = 0; % symbol for a-
        end

        % sampling of d
        p = p_d_a(a1);
        pom = rand();
        if (pom<p)
            d1 = 1;
        else
            d1 = 0; 
        end
        
        % sampling of f
        p = p_f_d(d1);
        pom = rand();
        if (pom<p)
            f1 = 1;
        else
            f1 = 0; 
        end

        if (f1==1) % if it is f- we reject the sample

            % sampling of b
            p = p_b_a(a1);
            pom = rand();
            if (pom<p)
                b1 = 1;
            else
                b1 = 0; 
            end

            % sampling of e
            p = p_e_ab(a1,b1);
            pom = rand();
            if (pom<p)
                e1 = 1;
            else
                e1 = 0; 
            end   
            a = [a a1]; % we add a new member to the array and increase the dimension nmo
            b = [b b1];
            d = [d d1];
            e = [e e1];
            f = [f f1];
            s1 = s1+1;
        end
        
    end
    
    ver = (length(e)-sum(e))/length(e); % probability that e- is conditional on f+. The length of e ie length(e) is equal to N = 10000. length(e)-sum(e) gives us the number of selections for which e-    
    vector_probability = [vector_probability ver];
    s = [s s1];
end

sr_s = int32(mean(s));
% Plotting
accurate_prob = 0.6428;
mean_prob = mean(vector_probability);
std_dev = std(vector_probability);
figure(1); 
subplot(3,1,1); hold all;
histogram(vector_probability,20);
plot([accurate_prob accurate_prob], [0 20], 'g', 'LineWidth', 3);
plot([mean_prob mean_prob], [0 20], 'r', 'LineWidth', 3);
plot([mean_prob+std_dev mean_prob+std_dev], [0 20], 'c', 'LineWidth', 3);
plot([mean_prob-std_dev mean_prob-std_dev], [0 20], 'c', 'LineWidth', 3);
legend('Histogram','Accurate value','Mean value','Standard deviation');
title('Sampling with rejection');

%% Likelihood weighting

clear all;
%close all;
clc;


Nr = 100;
vector_probability = [];
for j = 1:Nr
    N = 10000; % number of samples
    a = []; b = []; e = []; d = []; % We do not sample f because it is an evidence variable
    % f=f+
    w_d0 = 0.2; %  w_d0 is actually p(f+|d-) = 0.2; This will be used because d is the only parent of f
    w_d1 = 0.7; %  w_d1 is actually p(f+|d+) = 0.7;
    p_a = 0.7;  % the probability that A will be positive
    for i = 1:N
        % sampling of a
        pom = rand();
        if (pom<p_a)
            a1 = 1; % symbol for  a+
        else
            a1 = 0; % symbol for  a-
        end

        % sampling of d
        p = p_d_a(a1);
        pom = rand();
        if (pom<p)
            d1 = 1;
        else
            d1 = 0; 
        end

        % sampling of b
        p = p_b_a(a1);
        pom = rand();
        if (pom<p)
            b1 = 1;
        else
            b1 = 0; 
        end

        % sampling of e
        p = p_e_ab(a1,b1);
        pom = rand();
        if (pom<p)
            e1 = 1;
        else
            e1 = 0; 
        end   

        a = [a a1];
        b = [b b1];
        d = [d d1];
        e = [e e1];

    end
% w_d0 = p(f+|d-) = 0.2; w_d1 = p(f+|d+) = 0.7; 
    odb_en = (w_d0*sum((e==0)&(d==0)) + w_d1*sum((e==0)&(d==1))); % #(e-,*,*,*,f+) = #(e-,*,*,*,*)*p(f+|d) = #(e-,*,*,*,d-)*p(f+|d-) + #(e-,*,*,*,d+)*p(f+|d+)
    odb_ep = (w_d0*sum((e==1)&(d==0)) + w_d1*sum((e==1)&(d==1))); % #(e+,*,*,*,f+) = #(e+,*,*,*,*)*p(f+|d) = #(e+,*,*,*,d-)*p(f+|d-)+#(e+,*,*,*,d+)*p(f+|d+)

    alfa = 1/(odb_en + odb_ep);
    ver = alfa*odb_en; % probability that e- is given by f+
    vector_probability = [vector_probability ver];
end

% Plotting
accurate_prob = 0.6428;
mean_prob = mean(vector_probability);

std_dev = std(vector_probability);
figure(1); 
subplot(3,1,2); hold all;
histogram(vector_probability,20);
plot([accurate_prob accurate_prob], [0 20], 'g', 'LineWidth', 3);
plot([mean_prob mean_prob], [0 20], 'r', 'LineWidth', 3);
plot([mean_prob+std_dev mean_prob+std_dev], [0 20], 'c', 'LineWidth', 3);
plot([mean_prob-std_dev mean_prob-std_dev], [0 20], 'c', 'LineWidth', 3);
legend('Histogram','Accurate value','Mean value','Standard deviation');
title('Likelihood weighting');


%% Gibbs sampling
clear all;
%close all;
clc;

Nr = 100;
vector_probability = [];
for j = 1:Nr
    N = 10000; % the number of samples we take

    a = []; b = []; e = []; d = [];
    p_a = 0.7;
    [a,b,e,d] = initialization(p_a); % we randomly initialize all variables except f because it is proof
    for i = 1:N
        % a - we need all the children and the probability p(a) itself
        p_positive = 1; p_negative = 1; % p_positive is the set of factors that contain a+ and not the set of factors that contain a-
        
        %children
        p_positive = p_positive*(p_b_a(1)*(b(end)==1) + (1-p_b_a(1))*(b(end)==0)); % from a child b. Depending on whether b(end) i.e. the last value added to the sequence b is 1 or 0, we keep the first or second addition
        p_positive = p_positive*(p_d_a(1)*(d(end)==1) + (1-p_d_a(1))*(d(end)==0)); % from the child d
        p_positive = p_positive*(p_e_ab(1,b(end))*(e(end)==1) + (1-p_e_ab(1,b(end)))*(e(end)==0)); % from a child e. it turns out that p_positive = p(b|a+)*p(e|,a+,b)*p(d|a+)
        p_positive = p_positive*p_a; % p_positive = p(b|a+)*p(e|,a+,b)*p(d|a+)*p(a+)
        
        p_negative = p_negative*(p_b_a(0)*(b(end)==1) + (1-p_b_a(0))*(b(end)==0)); % from a child b
        p_negative = p_negative*(p_d_a(0)*(d(end)==1) + (1-p_d_a(0))*(d(end)==0)); % from a child d
        p_negative = p_negative*(p_e_ab(0,b(end))*(e(end)==1) + (1-p_e_ab(0,b(end)))*(e(end)==0)); % from a child e
        p_negative = p_negative*(1-p_a);
         % normalization
        alfa = 1/(p_positive+p_negative);
       
        p = p_positive*alfa; % this is how I normalize p(a+|b,d,e) to be p(a+|b,d,e) = p(b|a+)*p(e|,a+,b)*p(d|a+)*p(a+)*alfa =  p(b|a+)*p(e|,a+,b)*p(d|a+)*p(a+)/( p(b|a+)*p(e|,a+,b)*p(d|a+)*p(a+)+ p(b|a-)*p(e|,a-,b)*p(d|a-)*p(a-));
        pom = rand();
        if (pom<p)
            a1 = 1;
        else
            a1 = 0;
        end
        a = [a a1];

        % b
        p_positive = 1; p_negative = 1; % poz je skup cinioca koji sadrze b+ a neg koji sadrze b-
        % from a child e
        p_positive = p_positive*(p_e_ab(a(end),1)*(e(end)==1) + (1-p_e_ab(a(end),1))*(e(end)==0)); % from a child e 
        p_negative = p_negative*(p_e_ab(a(end),0)*(e(end)==1) + (1-p_e_ab(a(end),0))*(e(end)==0)); % from a child e 
        
        p_positive = p_positive*p_b_a(a(end));     % p_positive = p(e|a,b+)*p(b+|a);
        p_negative = p_negative*(1-p_b_a(a(end))); % p_negative = p(e|a,b-)*p(b-|a);
        % normalization
        alfa = 1/(p_positive+p_negative);
      
        p = p_positive*alfa;                  % p = p(e|a,b+)*p(b+|a)/(p(e|a,b+)*p(b+|a)+p(e|a,b-)*p(b-|a);
        pom = rand();
        if (pom<p)
            b1 = 1;
        else
            b1 = 0;
        end
        b = [b b1]; 

        % e - has only parents, no children
        p_positive = 1; p_negative = 1; % pos is a set of factors that contain e+ and neg that contain e--
        % normalization
        p_positive = p_positive*p_e_ab(a(end),b(end));     %p_positive = p(e+|a,b);
        p_negative = p_negative*(1-p_e_ab(a(end),b(end))); % p_negative =  p(e-|a,b);
        alfa = 1/(p_positive+p_negative);
       
        p = p_positive*alfa;                  % p = p(e+|a,b)/(p(e+|a,b)+p(e-|a,b))
        pom = rand();
        if (pom<p)
            e1 = 1;
        else
            e1 = 0;
        end
        e = [e e1]; 

        % d
        p_positive = 1; p_negative = 1; % pos is the set of factors that contain d+ and neg that contain d-
        % from a child f koje je f+
        p_positive = p_positive*p_f_d(1); % from a child f+
        p_negative = p_negative*p_f_d(0); % from a child f+
       
        p_positive = p_positive*p_d_a(a(end));     % p_positive = p(f+|d+)*p(d+|a);
        p_negative = p_negative*(1-p_d_a(a(end))); % p_negative = p(f+|d-)*p(d-|a);
        alfa = 1/(p_positive+p_negative);          
        % normalization
        p = p_positive*alfa;                      % p = p(f+|d+)*p(d+|a)/(p(f+|d+)*p(d+|a)+)+p(f+|d-)*p(d-|a));
        pom = rand();
        if (pom<p)
            d1 = 1;
        else
            d1 = 0;
        end
        d = [d d1];  

    end

    ver = sum(e==0)/(length(e)); % p(e-|f+) = p(e-,f+)/(p(e-,f+)+p(e+|f+)) 
    vector_probability = [vector_probability ver];
end

% Plotting
accurate_prob = 0.6428;
mean_prob = mean(vector_probability);
std_dev = std(vector_probability);


figure(1); 
subplot(3,1,3); hold all;
histogram(vector_probability,20);
plot([accurate_prob accurate_prob], [0 20], 'g', 'LineWidth', 3);
plot([mean_prob mean_prob], [0 20], 'r', 'LineWidth', 3);
plot([mean_prob+std_dev mean_prob+std_dev], [0 20], 'c', 'LineWidth', 3);
plot([mean_prob-std_dev mean_prob-std_dev], [0 20], 'c', 'LineWidth', 3);
legend('Histogram','Accurate value','Mean value','Standard deviation');
title('Gibbs sampling');





%%

function p = p_d_a(a)
if a==1
    p = 0.2;
else
    p = 0.7;
% returns the probability that d is d+
end

end

function p = p_f_d(d)
if d==1
    p = 0.7;
else
    p = 0.2;
% returns the probability that f is f+
end

end

function p = p_b_a(a)
if a==1
    p = 0.8;
else
    p = 0.3;
% returns the probability that b is b+
end

end

function p = p_e_ab(a,b)
if (a==0)&&(b==0)
    p = 0.4;
elseif (a==0)&&(b==1)
    p = 0.5;
elseif (a==1)&&(b==0)
    p = 0.7;
else
    p = 0.2;
end
% probability that e is e+

end

function [a, b, e, d] = initialization(p_a)
pom = rand();
if(pom<p_a)
    a = 1;
else
    a = 0;
end

p = p_b_a(a);
pom = rand();
if(pom<p)
    b = 1;
else
    b = 0;
end

p = p_d_a(a);
pom = rand();
if(pom<p)
    d = 1;
else
    d = 0;
end

p = p_e_ab(a,b);
pom = rand();
if(pom<p)
    e = 1;
else
    e = 0;
end

end