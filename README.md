# 4640 Terraform Make-Up Lab

## By Jessica, Cole, Kyle

## Initial Errors

### Error 1
**Issue:** Missing required argument `route_table_id`  
**Fix:** Corrected typo `route_tble_id` -> `route_table_id`

### Error 2
**Issue:** Unsupported argument `route_tble_id`  
**Fix:** Fixed spelling to `route_table_id`

### Error 3
**Issue:** Unsupported argument `subnt_id`  
**Fix:** Corrected to `subnet_id`

### Error 4
**Issue:** Unsupported argument `from_prt`  
**Fix:** Corrected to `from_port`

### Error 5
**Issue:** Invalid file path for cloud-init  
**Fix:** Changed path from  
`module/scripts/cloud-init.yaml` -> `scripts/cloud-init.yaml`

### Error 6
**Issue:** Reference to undeclared resource `aws_sbnet`  
**Fix:** Corrected to `aws_subnet`

---

## Screenshots

(Add your screenshots here)

Example:
![Error Screenshot](images/error.png)

---

## Final Result

- Terraform applied successfully
- EC2 instance created
- Nginx running
- SSH access confirmed
