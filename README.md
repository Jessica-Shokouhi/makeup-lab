# 4640 Terraform Make-Up Lab

## By Jessica, Cole, Kyle

## Initial Errors

<img width="2090" height="1574" alt="errors" src="https://github.com/user-attachments/assets/246536d6-1439-40f3-b683-0f75a842124d" />

### Error 1
**Issue:** Missing required argument `route_table_id`  
**Fix:** Corrected typo `route_tble_id` -> `route_table_id`

### Error 2
**Issue:** Unsupported argument `route_tble_id`  
**Fix:** Fixed spelling to `route_table_id`

### Error 3
**Issue:** Unsupported argument `subnt_id`  
**Fix:** Corrected to `subnet_id`

<img width="1966" height="1480" alt="spelling fix " src="https://github.com/user-attachments/assets/ed061f11-2f33-4de1-a801-cf9dce3bac45" />


### Error 4
**Issue:** Unsupported argument `from_prt`  
**Fix:** Corrected to `from_port`

<img width="2126" height="936" alt="spelling fix 2" src="https://github.com/user-attachments/assets/9c48d09b-4447-4fa1-82b5-e73f2552f3c7" />


### Error 5
**Issue:** Invalid file path for cloud-init  
**Fix:** Changed path from  
`module/scripts/cloud-init.yaml` -> `scripts/cloud-init.yaml`

<img width="2190" height="1202" alt="fixed path " src="https://github.com/user-attachments/assets/d84ac7b0-2c4f-486e-8d96-92a49ba77ade" />


### Error 6
**Issue:** Reference to undeclared resource `aws_sbnet`  
**Fix:** Corrected to `aws_subnet`

<img width="2074" height="1090" alt="spelling fix 3 " src="https://github.com/user-attachments/assets/4559d8e0-def6-472f-a451-c017d3c91c54" />


---

### After fixing errors
- terraform plan & apply runs successfully:
<img width="1938" height="1606" alt="terraform success" src="https://github.com/user-attachments/assets/f962cc6a-bb56-4dad-9cfe-a7bb530c58e7" />
<img width="1442" height="1502" alt="terraform apply success" src="https://github.com/user-attachments/assets/46ad80fe-8b9a-47f5-8b1e-862131e3e4c1" />


## Final Result

- Terraform applied successfully
- EC2 instance created
- Nginx running
<img width="1120" height="650" alt="curl success" src="https://github.com/user-attachments/assets/5a400c4e-497f-4d71-a815-032b70d1656f" />

<img width="2872" height="652" alt="nginx welcome " src="https://github.com/user-attachments/assets/a523d1b3-c6d8-412f-bf4c-da8801761017" />

- SSH access confirmed

<img width="1534" height="964" alt="ssh access" src="https://github.com/user-attachments/assets/59fedb2b-ce2a-4065-952e-a5183f4d0b20" />


