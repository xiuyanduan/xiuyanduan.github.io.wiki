```tex
\documentclass[11pt,a4paper]{article}
\usepackage{xeCJK} %xeCJK包
\usepackage[left=0cm,bottom=0cm]{geometry}
\usepackage{ulem}   % 下划线
\usepackage{color}  %  设置文字RGB值
\usepackage{type1cm}
\definecolor{ColorName}{RGB}{76,73,72}  % 设置字体颜色
\setCJKmainfont{SimHei} %设置默认中文字体黑体
\setCJKmonofont{KaiTi}  %用作另外一种字体设置
\setmainfont{Times New Roman} %设置英文字体
\begin{document}
\pagestyle{empty}   % 去掉页码
\color{ColorName}   % 使用上文定义的字体颜色
\begin{figure}[h!]  % 插入图片
\vspace{17.634mm}\hspace*{54.314mm}
\includegraphics[width=10.3977cm]{title.jpg}%
\end{figure}
%\vspace*{1cm}\hspace*{61.868mm}\fontsize{25.5pt}{18pt} {易感基因检测健康报告}
\vspace*{1cm}\hspace*{61.868mm}\Huge {易感基因检测健康报告}

\vspace*{1cm}\hspace*{45.158mm}\normalsize {姓\hspace{8mm}名:\uline {\qquad 张三 \qquad}}\hspace*{2.5cm}\normalsize{样本编号：\uline {\qquad 0123456789 \qquad}}

\vspace*{1cm}\hspace*{45.158mm}\normalsize {性\hspace{8mm}别:\uline {\hspace{12.5mm} 男 \hspace{12.5mm}}}\hspace*{2.5cm}\normalsize {采样日期：\uline {\qquad 2016-08-10 \qquad}}

\vspace*{1cm}\hspace*{45.158mm}\normalsize {出生日期:\uline {\qquad 1990-01-01 \hspace{5mm}}}\hspace*{2.5cm}\normalsize {接受日期：\uline {\qquad 2016-08-10 \qquad}}

\vspace*{1cm}\hspace*{45.158mm}\normalsize {样本类型:\uline {\qquad 基因检测 \qquad}}\hspace*{2.5cm}\normalsize {报告日期：\uline {\qquad 2016-08-10 \qquad}}
\begin{figure}[!ht]  % 插入图片
\centering
\vspace*{14.934mm}\hspace*{39.479mm}
\includegraphics[width=53.683mm]{jjk.jpg}%
\end{figure}
%\clearpage
\newgeometry{left=28.387mm,top=0mm,bottom=0mm} % 新页修改页边距
\begin{figure}[!ht]  % 插入图片
\vspace*{14.232mm}\hspace*{-28.387mm}
\includegraphics[width=181.992mm]{top2.jpg}%
\end{figure}
\begin{figure}[!ht]  % 插入图片
\hspace*{0.7mm}
\includegraphics[width=9.259mm]{green.jpg}%
\end{figure}
\fontsize{16pt}{3pt} \begin{flushleft}{尊敬的}
\uline {\quad 张三 \quad}
\end{flushleft}
~\\~\\
\ttfamily
\normalsize  {感谢您选择记健康DNA CORE易感基因检测产品。该检测涵盖了中国人群多发的8大类、50余项重大疾病和慢性疾病相关的重要且有价值的健康风险信息，包括24种肿瘤和26种慢性病，如心脑血管疾病、呼吸系统疾病、消化系统疾病等。\\
~\\
我们的目标是帮助您了解自己的内在患病风险，科学地干预和预防疾病的发生，助您享受一个健康的人生。\\
~\\
健康是人类永恒的追求，如何不生病、少生病是人们一直关注的话题。现代医学证明，除了外伤，几乎所有疾病都与基因有关。随着基因与疾病关系研究的深入，科学家发现不同人在相同环境下患同一疾病的几率或风险不同，携带有某类型基因的人比其他人更容易患该种疾病。这类型基因决定了人体易于患某种或某类疾病的倾向性，而这类人群一定具有相似又特定的基因特征，即携带某种疾病的易感基因。易感基因检测正是基于该原理，利用高准确度的基因检测技术平台和生物信息分析手段，获取基因密码，评估患病风险。记健康DNA CORE 易感基因检测能帮助您全面深刻了解自身，从而达到以下目的：\\
~\\
1.预测疾病风险：了解自身的疾病易感性，在健康或亚健康时便能准确预测患病风险;
2.疾病预防：根据检测结果报告主动调节影响健康的外在因素(饮食/运动/生活习惯/环境)，采取有针对性的干预和预防措施，降低患病风险;
3.健康建议：当您收到报告后，可以通过记健康APP咨询我们的专业医生团队，我们会根据您的检测报告提供健康建议；
4.精准健康管理方案：如果您希望进一步进行干预，记健康可提供优质的个体化健康管理方案。\\
~\\
在人生中，健康的价值远胜过声望和财富，愿您远离疾病，安康幸福。}
\begin{figure}[!ht]  % 插入图片
\hspace*{90.333mm}
\includegraphics[width=65.701mm]{sign.jpg}%
\end{figure}
\end{document}

```