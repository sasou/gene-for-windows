# gene-for-windows  
gene-for-windows   

gene dll扩展分x86、x64平台，同时区分NTS、Ts版本：  
8.6.0 (vs17)  
8.5.10 (vs17)  
8.4.25 (vs17)  
8.3.33 (vc16)  
8.2.33 (vc16)  
8.1.30 (vc16)  
8.0.8 (vc16)  
7.4.33 (vc15)   
7.3.10 (vc15)  
7.2.23 (vc15)  
7.1.32 (vc14)    
7.0.33 (vc14)    

注意选择对应版本的php编译运行环境（不能低于dll的版本）;   

php8.6 特别说明：php.net 官方 8.6 二进制改用 vs18（Visual Studio 2026）工具链构建，模块构建ID严格匹配编译器版本。本仓库 php8.6 目录下的 dll 为 vs17（Visual Studio 2022）构建，**不能加载进官方二进制**，仅适用于同样使用 vs17 自举编译的 PHP 8.6；使用官方二进制请等待 vs18 构建或自行编译。  
  
<a href="https://info.flagcounter.com/AEYx"><img src="https://s11.flagcounter.com/count2/AEYx/bg_FFFFFF/txt_000000/border_CCCCCC/columns_2/maxflags_10/viewers_0/labels_1/pageviews_1/flags_0/percent_0/" alt="Flag Counter" border="0"></a>