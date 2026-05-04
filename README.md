# Actions1
Actions 设置自动化工作流，自动更新for项目。

<img width="1766" height="266" alt="image" src="https://github.com/user-attachments/assets/0dc19f3e-1939-47e0-ad6c-b78067744bbd" />

### ➡ 点击 *Actions* 

<img width="1714" height="212" alt="image" src="https://github.com/user-attachments/assets/100f92d1-d994-4379-b6f8-906c353ac826" />

### ➡ 点击 *New workflows*

<img width="1461" height="356" alt="image" src="https://github.com/user-attachments/assets/baf07d11-dc3c-4c54-b537-ed0e9f4b435d" />

### ➡ 点击 **set up a workflow yourself**

<img width="1344" height="590" alt="image" src="https://github.com/user-attachments/assets/e4bd7d4a-a562-44a6-829e-f38493e1823f" />

### ➡ 1 点击 **把代码复制粘贴进去**

### ➡ 2 点击 **Settings**

<img width="962" height="692" alt="image" src="https://github.com/user-attachments/assets/de34156e-240e-4c69-bd58-89fe38bee135" />

  #### 右键新建网页打开 **Settings** 设置
 ➡ -2. 找到左侧 **Agents** -  **General**
  
 ➡ -3. 点击 **General**
  
 ➡ -4. 往下划到最后
  

<img width="1039" height="459" alt="image" src="https://github.com/user-attachments/assets/4bad6f8f-862c-40dc-a77d-02a7b1159fa2" />

➡ 1.  

默认是 **Read and write permissions**

修改为 **Read repository contents and packages permissions**

➡ 2.

点击 **save** 保存


<img width="946" height="671" alt="image" src="https://github.com/user-attachments/assets/eaa7e34f-9aa8-472e-b1dc-5d6ca5d1c2b3" />

➡ 1.
点击 **secrets and variables**

➡ 2.

点击 **Actions**

secrets 里要设置两个密钥 TELEGRAM_CHAT_ID 和 TELEGRAM_TOKEN 

记得选 *secrets* 是密钥 【加密，不会显示】，*variables* 是变量【明文，会暴露】

 ---
  
  #### 设置 * Settings * 完毕回到之前那个网页


<img width="1344" height="590" alt="image" src="https://github.com/user-attachments/assets/e4bd7d4a-a562-44a6-829e-f38493e1823f" />
  
### ➡ 3 设置完上面两个操作后，回到这边网页，点击 * Commit changes * 保存并上传

<img width="829" height="625" alt="image" src="https://github.com/user-attachments/assets/456c49e9-deb3-4705-8b9b-a7740c6e8706" />

upstream_sync_repo: maillab/cloud-mail   如果你要其他项目也运行这个自动更新工作流，把【maillab/cloud-mail】修改成你需要自动更新的工作流就可以了。
