# Ghi chú phát triển site:

### Bổ sung cấu hình, bảng

```
INSERT INTO `nv4_vi_elearning_config` (`config_name`, `config_value`) VALUES ('api_key', ''), ('api_secret', '');
INSERT INTO `nv4_vi_elearning_config` (`config_name`, `config_value`) VALUES ('api_url', ''), ('api_module', '');
UPDATE `nv4_vi_elearning_config` SET config_value='' WHERE `config_name`='fileserver' AND `config_value`='0';
```

```
CREATE TABLE nv4_vi_elearning_tmp_files (
  id int(11) unsigned NOT NULL AUTO_INCREMENT,
  session_id varchar(250) NOT NULL DEFAULT '' COMMENT 'Id phiên làm việc, lấy md5 cái nv_check_session',
  userid mediumint(8) unsigned NOT NULL DEFAULT '0' COMMENT 'ID thành viên tải lên nếu có',
  server_id smallint(5) unsigned NOT NULL DEFAULT '0' COMMENT 'ID server upload',
  file_name varchar(255) NOT NULL DEFAULT '' COMMENT 'Tên file gốc',
  file_path varchar(255) NOT NULL DEFAULT '' COMMENT 'Đường dẫn file',
  scorm_path varchar(255) NOT NULL DEFAULT '' COMMENT 'Đường dẫn thư mục SCORM',
  filesize double unsigned NOT NULL DEFAULT '0' COMMENT 'Kích thước file',
  uploadtime int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'Thời gian tải lên',
  uploadip varchar(45) NOT NULL DEFAULT '' COMMENT 'IP tải lên',
  PRIMARY KEY (id),
  KEY session_id (session_id),
  KEY userid (userid),
  KEY server_id (server_id)
) ENGINE=InnoDB;
DROP TABLE nv4_vi_elearning_tmp;
```

