- **Q:** I get a `bad_alloc` error when generating the Standard Design during AdditionComplete analysis. What should I do?
    - **A:** This error is related to system memory availability, not a deterministic modeling error in your project. Some users have resolved it by rebooting the computer and rerunning the analysis. You may also try closing other memory-intensive applications before running the analysis again.

        An example error message:
        
        <img width="213" height="123" alt="image" src="https://github.com/user-attachments/assets/60677843-2db0-418e-b1a7-524688084216" />


        ```
        Error (bad_alloc caught) adding new model via BEMProc BEMPX_AddModel()
        Error generating Standard model
        Analysis aborted
        ```
