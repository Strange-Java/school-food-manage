<template>
  <div class="_list">
      <div class="search-table">
        <div class="search">
            <el-row :gutter="10" style="padding:10px">
                <el-col :xs="24" :sm="12" :md="8" :lg="8" :xl="8">
                    <span class="search-title">餐厅:</span>
                    <el-select clearable style="margin-top:10px" size="mini" v-model="search.restId" placeholder="请选择">
                      <el-option v-for="(item,index) in restaurant" :key="index"
                        :label="item.name"
                        :value="item.id">
                      </el-option>
                    </el-select>
                </el-col>
                <el-col :xs="24" :sm="12" :md="8" :lg="8" :xl="8">
                    <span class="search-title">学校:</span>
                    <el-select clearable style="margin-top:10px" size="mini" v-model="search.schoolId" placeholder="请选择">
                      <el-option v-for="(item,index) in school" :key="index"
                        :label="item.name"
                        :value="item.id">
                      </el-option>
                    </el-select>
                </el-col>
                <el-col :xs="24" :sm="12" :md="8" :lg="8" :xl="8">
                    <span class="search-title">名称:</span>
                    <el-input
                        style="margin-top:10px"
                        size="mini"
                        placeholder="请输入名称"
                        v-model="search.name">
                    </el-input>
                </el-col>
                <el-col :xs="24" :sm="12" :md="8" :lg="8" :xl="8">
                    <span class="search-title">窗口:</span>
                    <el-input
                        style="margin-top:10px"
                        size="mini"
                        placeholder="请输入窗口"
                        v-model="search.address">
                    </el-input>
                </el-col>
                <el-col :xs="24" :sm="12" :md="8" :lg="8" :xl="8">
                    <span class="search-title">营业时间:</span>
                    <el-input
                        style="margin-top:10px"
                        size="mini"
                        placeholder="请输入营业时间"
                        v-model="search.open">
                    </el-input>
                </el-col>
                <el-col :xs="24" :sm="12" :md="8" :lg="8" :xl="8">
                    <span class="search-title">内容:</span>
                    <el-input
                        style="margin-top:10px"
                        size="mini"
                        placeholder="请输入内容"
                        v-model="search.content">
                    </el-input>
                </el-col>
                <el-col :xs="24" :sm="12" :md="8" :lg="8" :xl="8">
                    <span class="search-title">状态:</span>
                    <el-select style="margin-top:10px" size="mini" v-model="search.state" placeholder="请选择">
                      <el-option
                        label="待审核"
                        value="2">
                      </el-option>
                      <el-option
                        label="审核通过"
                        value="1">
                      </el-option>
                      <el-option
                        label="未通过"
                        value="0">
                      </el-option>
                    </el-select>
                </el-col>
                <el-col :xs="24" :sm="12" :md="8" :lg="8" :xl="8">
                    <el-button style="margin-top:10px" size="mini" icon="el-icon-search" type="primary" @click="searchPage">查询</el-button>
                    <el-button style="margin-top:10px" size="mini" icon="el-icon-refresh" @click="refresh">重置</el-button>
                </el-col>
            </el-row>
        </div>
        <div class="table">
            <el-row style="padding-top:10px;margin-left:10px">
                <el-button type="primary" size="mini" icon="el-icon-plus" plain @click="add">新增</el-button>
                <el-button type="success" :disabled="update.length != 1 ?true:false" size="mini" icon="el-icon-edit" plain @click="updateDataBtn">修改</el-button>
                <el-button type="danger" :disabled="update.length <= 0 ?true:false" size="mini" icon="el-icon-delete" plain @click="deleteDataBtn">删除</el-button>
            </el-row>
            <el-table
            v-loading="loading"
            :data="tableData"
            :header-cell-style="{
              'background-color': '#FAFAFA',
            }"
            :row-style="{
              'font-size': '15px',
              'font-family':'黑体',
              'white-space': 'nowrap'
            }"
            @selection-change="handleSelectionChange"
            stripe
            style="width: 100%">
            <el-table-column
              type="selection"
              width="55">
            </el-table-column>
            <el-table-column
              prop="image"
              label="图片"
              >
              <template slot-scope="scope">
                <img style="width:50px;height:50px" :src="scope.row.image.split(',')[0]">
              </template>
            </el-table-column>
            <el-table-column
              prop="restName"
              label="餐厅"
              >
            </el-table-column>
            <el-table-column
              prop="schoolName"
              label="学校"
              >
            </el-table-column>
            <el-table-column
              prop="name"
              label="名称"
              >
            </el-table-column>
            <el-table-column
              prop="address"
              label="窗口"
              >
            </el-table-column>
            <el-table-column
              prop="open"
              label="营业时间"
              >
            </el-table-column>
            <el-table-column
              prop="state"
              label="状态"
              >
              <template slot-scope="scope">
                <div v-if="scope.row.state == 2">待审核</div>
                <div v-if="scope.row.state == 1">审核通过</div>
                <div v-if="scope.row.state == 0">未通过</div>
              </template>
            </el-table-column>
            <el-table-column
              prop="createTime"
              label="创建时间"
              >
            </el-table-column>
            <el-table-column
              label="操作"
              width="380"
              >
              <template slot-scope="scope">
                <el-button size="mini" type="info" @click="toComment(scope.row.id)">评论</el-button>
                <el-button size="mini" v-if="scope.row.state == 2" type="primary" @click="editFoodList(scope.row.id,1)">通过</el-button>
                <el-button size="mini" v-if="scope.row.state == 2" type="warning" @click="editFoodList(scope.row.id,0)">未通过</el-button>
                <el-button size="mini" type="success" @click="updateData(scope.row.id)">修改</el-button>
                <el-popconfirm
                  style="margin-left:5px"
                  confirm-button-text='确认'
                  cancel-button-text='取消'
                  icon="el-icon-info"
                  icon-color="red"
                  title="确认删除选中的数据？"
                  @confirm="deleteDate(scope.row.id)"
                >
                  <el-button size="mini" slot="reference" type="danger">删除</el-button>
                </el-popconfirm>
              </template>
            </el-table-column>
          </el-table>
          <el-pagination
            background
            layout="total, sizes, prev, pager, next, jumper"
            :page-sizes="[10, 20, 50, 100]"
            :page-size="search.pageSize"
            :current-page="search.pageNumber"
            @size-change="handleSizeChange"
            @current-change="handleCurrentChange"
            :total="total">
          </el-pagination>
          </div>
        </div>
      <add @addFalse="addFalse" :addVisible = "addVisible"></add>
      <update @updateFalse="updateFalse" :updateId = "updateId" :updateVisible = "updateVisible"></update>
    </div>
  </div>
</template>

<script>
  import {getFoodListPage,removeFoodList,getFoodRestaurantList,getFoodSchoolList,editFoodList} from '../../../api/api' 
  import add from '../../../components/system/list/addFoodList'
  import update from '../../../components/system/list/updateFoodList'
  export default {
    data() {
      return{
        loading: true,
        update: [],
        remove: [],
        school: [],
        restaurant: [],
        updateId: "",
        addVisible: false,
        updateVisible: false,
        search: {
            restId: "",
            schoolId: "",
            name: "",
            address: "",
            open: "",
            content: "",
            state: "",
            pageNumber: 1,
            pageSize:10
        },
        total: 0,
        tableData: []
      }
    },
    components: {
      add,
      update
    },
    methods: {
      toComment(id) {
        var param = {
            "name": "分享评论",
            "url": "/comment?id=" + id
        }
        this.$store.commit('menu/addActiveMenu', param)
        this.$router.push("/comment?id=" + id)
        this.$store.commit('menu/setActiveMenu', "/comment?id=" + id)
      },
      editFoodList(id,state) {
        var param = {
          id: id,
          state: state
        }
        editFoodList(param).then(res => {
          if (res.code == 1000) {
            this.$message({
                message: '操作成功',
                type: 'success'
            });
            this.query()
          }
        })
      },
      getFoodRestaurantList() {
          getFoodRestaurantList().then(res => {
              if (res.code == 1000) {
                  this.restaurant = res.data
              }
          })
      },
      getFoodSchoolList() {
          getFoodSchoolList().then(res => {
              if (res.code == 1000) {
                  this.school = res.data
              }
          })
      },
      searchPage() {
        this.search.pageNumber = 1
        this.query()
      },
      query() {
        getFoodListPage(this.search).then(res => {
          if(res.code == 1000) {
            this.tableData = res.data.records
            this.total = res.data.total
            this.loading = false
          } else {
            this.$notify.error({
              title: '错误',
              message: res.message
            });
          }
        })
      },
      refresh() {
        this.search.restId = ""
        this.search.schoolId = ""
        this.search.name = ""
        this.search.address = ""
        this.search.open = ""
        this.search.content = ""
        this.search.state = ""
        this.query()
      },
      handleCurrentChange(val) {
        this.search.pageNumber = val
        this.query()
      },
      handleSizeChange(val) {
        this.search.pageSize = val
        this.query()
      },
      handleSelectionChange(val) {
        this.update = []
        this.remove = []
        for (let i = 0;i < val.length;i++) {
          var item = val[i]
          this.update.push(item.id)
          this.remove.push(item.id)
        }
      },
      add() {
        this.addVisible = true
      },
      addFalse() {
        this.addVisible = false
        this.query()
      },
      updateFalse() {
        this.updateId = ''
        this.updateVisible = false
        this.query()
      },
      updateData(id) {
        this.updateId = id
        this.updateVisible = true
      },
      updateDataBtn() {
        this.updateData(this.update[0])
      },
      deleteDataBtn() {
        this.$confirm('确定删除选中的'+ this.remove.length +'条数据?', '提示', {
          confirmButtonText: '确定',
          cancelButtonText: '取消',
          type: 'warning'
        }).then(() => {
          this.deleteDate(this.remove.join(","))
        }).catch(() => {
                 
        });
      },
      deleteDate(ids) {
        removeFoodList({ids:ids}).then(res => {
            if(res.code == 1000) {
              this.$message({
                type: 'success',
                message: '删除成功!'
              });
              this.query()
            } else {
              this.$notify.error({
                title: '错误',
                message: res.message
              });
            }
          })
      },
    },
    mounted() {
      this.getFoodRestaurantList()
      this.getFoodSchoolList()
      this.query()
    }
 }
</script>
<style lang=scss scoped>
  .search-table {
      width: 100%;
  }
  .search {
      background: #ffffff;
      border-radius: 7px;
      box-shadow: 0 2px 12px 0 rgba(0,0,0,.1)
  }
  .table {
      background: #ffffff;
      border-radius: 7px;
      box-shadow: 0 2px 12px 0 rgba(0,0,0,.1);
      margin-top: 10px
  }
  .el-col {
      display: flex;
      flex-direction: row;
      align-items: center;
  }
  .search-title {
      font-family: '黑体';
      float: right;
      white-space: nowrap;
      font-size: 14px;
      margin-top:10px;
      width: 63px;
      text-align: right;
  }
  .el-table {
      padding: 10px;
  }
  .el-dialog__header {
    border-bottom: 1px solid #F4F8F9 !important;
  }
  .el-dialog {
    border-radius: 10px!important;
  }
</style>