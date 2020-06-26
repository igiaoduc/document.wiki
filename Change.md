# Ghi chú phát triển site:

### Bổ sung cấu hình
```
INSERT INTO `nv4_vi_elearning_config` (`config_name`, `config_value`) VALUES ('api_key', ''), ('api_secret', '');
INSERT INTO `nv4_vi_elearning_config` (`config_name`, `config_value`) VALUES ('api_url', ''), ('api_module', '');
UPDATE `nv4_vi_elearning_config` SET config_value='' WHERE `config_name`='fileserver' AND `config_value`='0';
```

