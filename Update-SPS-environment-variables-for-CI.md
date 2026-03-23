### Update existing values
Update the corresponding values in SPS [secrets manager](https://cloud.ibm.comcrn%3Av1%3Abluemix%3Apublic%3Asecrets-manager%3Aus-south%3Aa%2F66fb4c91640a46518095f88687831d20%3A034c92f8-3230-4e3a-9ee1-2408acb4f7c4%3A%3A?paneId=manageSecrets#/manageSecrets) by searching for **kaizen**.

<img width="250" alt="Search Kaizen" src="https://github.com/user-attachments/assets/a1f81053-c057-411c-8dd2-bb3947b9e498" />

### Add new envs

1. **Add env in SPS [secrets manager](https://cloud.ibm.com...) as arbitrary value.**
   <details>
   <summary>📸 View step-by-step screenshots</summary>
   <br />
   <img width="800" height="400" alt="Add env 1" src="https://github.com/user-attachments/assets/0f9e73da-bcf0-4074-9ff1-9fde7de7695e" />
   <img width="800" height="400" alt="Add env 2" src="https://github.com/user-attachments/assets/06c301b5-f7d2-4093-ae1c-0dbee8bcf1d6" />
   </details>

2. **Update the corresponding envs in [SPS](https://github.ibm.com/Agentic-Middleware-Toolkit/sps-config-umbrella-compliance/blob/main/ci/kaizen/utils/set-env-vars.sh) repo.**
   <br /><img width="370" alt="Update repo" src="https://github.com/user-attachments/assets/d4f1bbac-977c-4d3c-bf59-9fa34b57a971" />

3. **Assign the envs value in pipeline.**
   > **Note:** This value should match the name you created after `get_env` in *Step 2*.

   <details>
   <summary>📸 View pipeline configuration screenshots</summary>
   <br />
   <img width="1000" alt="Pipeline Assignment 1" src="https://github.com/user-attachments/assets/3369e142-ced3-4cbc-bbbd-658c6d48284f" />
   <br />
   <img width="800" alt="Pipeline Assignment 2" src="https://github.com/user-attachments/assets/30d07eaf-7140-4a47-8c96-56259b133e99" />
   </details>
