## Install Software

Install software package from playbook.

```bash
cd ~/projects/school
ansible-playbook -i hosts playbooks/setup_student_account.yml --limit edufleet
```