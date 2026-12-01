# Changes to `backend/app/services/cluster_service.py`

## Change A — Pass hub IP to Terraform

Find the `tf_vars = { ... }` block in `run_terraform_cluster()` and add one line:

```python
    tf_vars = {
        "access_key": os.getenv("HCS_ACCESS_KEY"),
        "secret_key": os.getenv("HCS_SECRET_KEY"),
        "cluster_name": cluster_name,
        "image_id": cluster_data["image_id"].strip(),
        "security_group_id": cluster_data["security_group_id"],
        "administrator_password": cluster_data["administrator_password"],
        "subnet_id": cluster_data["subnet_id"],
        "availability_zone": cluster_data["availability_zone"],
        "master_flavor_id": cluster_data["master_flavor_id"],
        "worker_flavor_id": cluster_data["worker_flavor_id"],
        "system_disk_type": cluster_data.get("system_disk_type", "SSD"),
        "system_disk_size": cluster_data["system_disk_size"],
        "worker_count": cluster_data["worker_count"],
        "ssh_public_key": public_key_line,
        # ADD THIS LINE:
        "self_healing_hub_ip": os.getenv("SELF_HEALING_HUB_IP", ""),
    }
```

## Change B — Save user choice in DB

In `_create_cluster_background()`, find the `Cluster(...)` constructor and add the last field:

```python
        cluster = Cluster(
            user_id=user_id,
            name=payload.cluster_data["cluster_name"],
            status="creating",
            worker_count=payload.cluster_data["worker_count"],
            master_flavor_id=payload.cluster_data["master_flavor_id"],
            worker_flavor_id=payload.cluster_data["worker_flavor_id"],
            image_id=payload.cluster_data["image_id"].strip(),
            availability_zone=payload.cluster_data["availability_zone"],
            security_group_id=payload.cluster_data["security_group_id"],
            subnet_id=payload.cluster_data["subnet_id"],
            system_disk_size=payload.cluster_data["system_disk_size"],
            master_public_ip=master_public_ip,
            master_private_ip=master_private_ip,
            worker_public_ips=json.dumps(worker_private_ips),
            ssh_private_key=ssh_private_key_pem,
            terraform_state_dir=state_dir_name,
            # ADD THIS LINE:
            enable_self_healing=payload.cluster_data.get("enable_self_healing", False),
        )
```

## Change C — Trigger registration after K8s is ready

Find this block in `_create_cluster_background()`:

```python
        cluster.status = "running"
        cluster.kubeconfig = kubeconfig
        db.commit()
```

Add immediately after it:

```python
        # ── Register with self-healing hub if requested ──────────────────────
        if cluster.enable_self_healing:
            from app.services.self_healing_service import register_spoke_with_hub
            register_spoke_with_hub(cluster, ssh_key, db)
```
