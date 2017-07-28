````````````package hadoop;

import com.alibaba.fastjson.JSON;
import com.alibaba.fastjson.JSONObject;
import org.apache.hadoop.conf.Configuration;
import org.apache.hadoop.fs.FileStatus;
import org.apache.hadoop.fs.FileSystem;
import org.apache.hadoop.fs.Path;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.ArrayList;
import java.util.List;

/**
 * Created by daibd19671 on 2017/7/28.
 */
public class HdfsToHiveQL {

    public static List<String> list = new ArrayList();

    static {
        list.add("/output/adviser/stock_hold_cycle_tag/stock_hold_cycle_not_end_user_id");
        list.add("/output/adviser/stock_hold_cycle_tag/stock_hold_cycle_user_id");
        list.add("/output/adviser/stock_hold_cycle_tag/adviser_hold_cycle_ratio");
        list.add("/output/customer/stock_hold_cycle_tag/customer_hold_cycle_ratio");
        list.add("/output/adviser/stock_hold_cycle_tag/combine_hold_cycle_ratio");
        list.add("/output/adviser/interest_industry_result");
        list.add("/output/customer/interest_output");
        list.add("/output/customer/customer_deliver_count");
        list.add("/output/combine/deliver_num");
        list.add("/output/adviser/deliver_num");
        list.add("/output/adviser/user_stock_interest/score_name_count");
        list.add("/output/combine/combine_stock_interest/score_count");
        list.add("/output/combine/interest_industry_score");
        list.add("/output/combine/combine_deliver_avg_time");
        list.add("/output/adviser/adviser_deliver_avg_time");
        list.add("/output/adviser/stock_hold_cycle_tag/combine_hold_cycle_ratio");
        list.add("/output/customer/income_analy/busin_account_stock_income");
        list.add("/output/customer/income_analy/user_years_stock_income_ratio");
        list.add("/output/customer/income_analy/user_industry_stock_income");
        list.add("/output/customer/income_analy/user_years_industry_income_ratio");
        list.add("/output/customer/income_analy/busin_account_stock_profit_score");
        list.add("/output/customer/income_analy/busin_account_stock_loss_score");
        list.add("/output/adviser/stock_hold_cycle_tag/stock_hold_cycle_score_count");
        list.add("/output/customer/user_stock_interest/score_name_count");
        list.add("/output/combine/trans_income_score/score_count");
        list.add("/output/combine/combine_timing_avg_score");
        list.add("/output/combine/trans_stable_score/score_count");
        list.add("/output/combine/combine_boldness_score");
        list.add("/output/combine/combine_discipline_score");
        list.add("/output/combine/combine_ability_score");
        list.add("/user/root/input/accountanalysis/industrystock");

    }

    public static void main(String[] args) throws IOException {
        Configuration conf = new Configuration();
        conf.set("fs.default.name", "hdfs://10.253.0.56:9000");
        FileSystem fs = FileSystem.get(conf);
        StringBuilder sb = new StringBuilder();
        for (String s : list) {
            Path path = new Path(s);
            if (!fs.exists(path)) {
                System.out.println("==============路径：" + s + " 不存在");
                continue;
            }
            FileStatus[] status = fs.listStatus(path);
            String line = null;
            for (FileStatus statu : status) {
                if (statu.getPath().toString().indexOf("SUCCESS") != -1) {
                    continue;
                }
                BufferedReader fds = new BufferedReader(new InputStreamReader(fs.open(statu.getPath())));
                line = fds.readLine();
            }
            JSONObject json = JSON.parseObject(line);
            if (line != null) {
//                System.out.println("==============路径：" + s + " 读取结束");
            }else{
                System.out.println("==============路径：" + s + " 文件内容为空");
                continue;
            }

            String tableName = s.split("/")[s.split("/").length - 1];
            String externalTableName = tableName + "_ext";
            sb.append("--------------------------------------------------");
            sb.append("\r\n");
            sb.append("drop table ").append(externalTableName).append(";");
            sb.append("\r\n");
            sb.append("drop view if exists ").append(tableName).append(";");
            sb.append("\r\n");
            sb.append("create external table ").append(externalTableName).append("(json string) location '").append(s).append("';");
            sb.append("\r\n");
            sb.append("create view if not exists ").append(tableName).append(" as ");
            sb.append("select a.* from ").append(externalTableName).append(" lateral view ");
            sb.append("json_tuple(json,");
            int index = 1;
            for (String key : json.keySet()) {
                sb.append("'").append(key).append("'");
                if (index != json.keySet().size()) {
                    sb.append(",");
                }
                index++;
            }
            sb.append(")a as ");
            index = 0;
            for (String key : json.keySet()) {
                if(key.equals("date")){
                    key = key.replace("date","date_time");
                }
                sb.append(key);
                if (index != json.keySet().size() - 1) {
                    sb.append(",");
                }
                index++;
            }
            sb.append(";");
            sb.append("\r\n");
            sb.append("--------------------------------------------------");
        }

        java.nio.file.Path p = Paths.get("d://HiveQL.q");
        Files.write(p, sb.toString().getBytes());
    }
}
````````````