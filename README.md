[deepseek_python_20251028_0ec30c.py](https://github.com/user-attachments/files/24120804/deepseek_python_20251028_0ec30c.py)
#!/usr/bin/env python3
"""
TokenGuard 安装脚本
版本: 1.0.0
"""

import os
import sys
import shutil
import subprocess
import platform
from pathlib import Path
import venv
import json

class TokenGuardInstaller:
    def __init__(self):
        self.project_name = "TokenGuard"
        self.version = "1.0.0"
        self.install_dir = None
        self.is_windows = platform.system() == "Windows"
        self.is_linux = platform.system() == "Linux"
        self.is_mac = platform.system() == "Darwin"
        
    def print_banner(self):
        """打印安装横幅"""
        banner = f"""
        ╔══════════════════════════════════════════════╗
        ║              TokenGuard 安装程序             ║
        ║                版本 {self.version}                 ║
        ║          代币安全分析工具 - 自用版           ║
        ╚══════════════════════════════════════════════╝
        """
        print(banner)
    
    def get_install_directory(self):
        """获取安装目录"""
        default_dir = {
            "Windows": Path.home() / "TokenGuard",
            "Linux": Path.home() / "TokenGuard", 
            "Darwin": Path.home() / "TokenGuard"
        }
        
        system = platform.system()
        default_path = default_dir.get(system, Path.home() / "TokenGuard")
        
        print(f"\n请选择安装目录 (默认: {default_path}):")
        user_input = input("> ").strip()
        
        if user_input:
            install_path = Path(user_input)
        else:
            install_path = default_path
        
        # 确保目录存在
        install_path.mkdir(parents=True, exist_ok=True)
        
        return install_path
    
    def check_python_version(self):
        """检查Python版本"""
        version = sys.version_info
        if version.major < 3 or (version.major == 3 and version.minor < 8):
            print("❌ 需要 Python 3.8 或更高版本")
            print(f"当前版本: {sys.version}")
            return False
        return True
    
    def create_virtualenv(self, install_dir):
        """创建虚拟环境"""
        venv_path = install_dir / "venv"
        print(f"\n🔧 创建虚拟环境: {venv_path}")
        
        try:
            venv.create(venv_path, with_pip=True)
            print("✅ 虚拟环境创建成功")
            return venv_path
        except Exception as e:
            print(f"❌ 虚拟环境创建失败: {e}")
            return None
    
    def get_pip_path(self, venv_path):
        """获取虚拟环境中的pip路径"""
        if self.is_windows:
            pip_path = venv_path / "Scripts" / "pip.exe"
        else:
            pip_path = venv_path / "bin" / "pip"
        
        return pip_path
    
    def get_python_path(self, venv_path):
        """获取虚拟环境中的Python路径"""
        if self.is_windows:
            python_path = venv_path / "Scripts" / "python.exe"
        else:
            python_path = venv_path / "bin" / "python"
        
        return python_path
    
    def install_requirements(self, pip_path, requirements_file):
        """安装依赖包"""
        print(f"\n📦 安装依赖包...")
        
        try:
            # 升级pip
            subprocess.run([str(pip_path), "install", "--upgrade", "pip"], 
                         check=True, capture_output=True)
            
            # 安装依赖
            result = subprocess.run(
                [str(pip_path), "install", "-r", str(requirements_file)],
                capture_output=True, text=True, check=True
            )
            print("✅ 依赖包安装成功")
            return True
        except subprocess.CalledProcessError as e:
            print(f"❌ 依赖包安装失败: {e}")
            if e.stderr:
                print(f"错误信息: {e.stderr}")
            return False
    
    def copy_source_files(self, install_dir):
        """复制源代码文件"""
        print(f"\n📁 复制程序文件...")
        
        # 当前脚本所在目录
        current_dir = Path(__file__).parent
        
        # 目标目录结构
        dirs_to_create = [
            install_dir / "src" / "core",
            install_dir / "src" / "utils", 
            install_dir / "src" / "config",
            install_dir / "src" / "gui",
            install_dir / "config",
            install_dir / "reports",
            install_dir / "logs",
            install_dir / "cache"
        ]
        
        for dir_path in dirs_to_create:
            dir_path.mkdir(parents=True, exist_ok=True)
        
        # 复制文件
        files_to_copy = {
            # 主程序文件
            "src/main.py": install_dir / "src" / "main.py",
            "src/__init__.py": install_dir / "src" / "__init__.py",
            
            # 核心模块
            "src/core/__init__.py": install_dir / "src" / "core" / "__init__.py",
            "src/core/analyzer.py": install_dir / "src" / "core" / "analyzer.py",
            
            # 工具模块
            "src/utils/__init__.py": install_dir / "src" / "utils" / "__init__.py",
            "src/utils/logger.py": install_dir / "src" / "utils" / "logger.py",
            
            # 配置模块
            "src/config/__init__.py": install_dir / "src" / "config" / "__init__.py",
            "src/config/settings.py": install_dir / "src" / "config" / "settings.py",
            
            # 配置文件
            "config/config.json": install_dir / "config" / "config.json",
            "config/api_keys.json": install_dir / "config" / "api_keys.json",
            
            # 依赖文件
            "requirements.txt": install_dir / "requirements.txt",
            "README.md": install_dir / "README.md"
        }
        
        for src, dst in files_to_copy.items():
            try:
                src_path = current_dir / src
                if src_path.exists():
                    shutil.copy2(src_path, dst)
                    print(f"  ✅ 复制: {src} -> {dst}")
                else:
                    print(f"  ⚠️  文件不存在: {src_path}")
            except Exception as e:
                print(f"  ❌ 复制失败 {src}: {e}")
        
        print("✅ 文件复制完成")
    
    def create_start_scripts(self, install_dir, python_path):
        """创建启动脚本"""
        print(f"\n🚀 创建启动脚本...")
        
        # 主程序路径
        main_program = install_dir / "src" / "main.py"
        
        if self.is_windows:
            # 创建批处理文件
            bat_content = f'''@echo off
chcp 65001 >nul
echo 启动 TokenGuard...
"{python_path}" "{main_program}"
pause
'''
            bat_file = install_dir / "start_token_guard.bat"
            with open(bat_file, 'w', encoding='utf-8') as f:
                f.write(bat_content)
            
            # 创建PowerShell脚本
            ps_content = f'''# TokenGuard 启动脚本
Write-Host "启动 TokenGuard..." -ForegroundColor Green
& "{python_path}" "{main_program}"
Read-Host "按回车键退出"
'''
            ps_file = install_dir / "start_token_guard.ps1"
            with open(ps_file, 'w', encoding='utf-8') as f:
                f.write(ps_content)
                
            print("✅ 创建 Windows 启动脚本")
            
        else:
            # 创建Shell脚本
            shell_content = f'''#!/bin/bash
echo "启动 TokenGuard..."
"{python_path}" "{main_program}"
'''
            shell_file = install_dir / "start_token_guard.sh"
            with open(shell_file, 'w', encoding='utf-8') as f:
                f.write(shell_content)
            
            # 设置执行权限
            os.chmod(shell_file, 0o755)
            print("✅ 创建 Linux/Mac 启动脚本")
    
    def create_desktop_shortcut(self, install_dir):
        """创建桌面快捷方式（Windows）"""
        if not self.is_windows:
            return
            
        try:
            import winshell
            from win32com.client import Dispatch
            
            desktop = winshell.desktop()
            shortcut_path = os.path.join(desktop, "TokenGuard.lnk")
            
            target = install_dir / "start_token_guard.bat"
            wDir = str(install_dir)
            icon = str(install_dir / "src" / "main.py")  # 使用Python图标
            
            shell = Dispatch('WScript.Shell')
            shortcut = shell.CreateShortCut(shortcut_path)
            shortcut.Targetpath = str(target)
            shortcut.WorkingDirectory = wDir
            shortcut.IconLocation = icon
            shortcut.save()
            
            print("✅ 创建桌面快捷方式")
        except Exception as e:
            print(f"⚠️  无法创建桌面快捷方式: {e}")
    
    def create_uninstall_script(self, install_dir):
        """创建卸载脚本"""
        print(f"\n🗑️  创建卸载脚本...")
        
        if self.is_windows:
            uninstall_content = f'''@echo off
echo 正在卸载 TokenGuard...
echo 安装目录: {install_dir}
set /p confirm="确认卸载? (y/n): "
if /i "%confirm%" neq "y" (
    echo 取消卸载
    pause
    exit /b 0
)

echo 正在删除文件...
rmdir /s /q "{install_dir}"
echo TokenGuard 已卸载
pause
'''
            uninstall_file = install_dir / "uninstall.bat"
            with open(uninstall_file, 'w', encoding='utf-8') as f:
                f.write(uninstall_content)
        else:
            uninstall_content = f'''#!/bin/bash
echo "正在卸载 TokenGuard..."
echo "安装目录: {install_dir}"
read -p "确认卸载? (y/n): " confirm

if [ "$confirm" != "y" ] && [ "$confirm" != "Y" ]; then
    echo "取消卸载"
    exit 0
fi

echo "正在删除文件..."
rm -rf "{install_dir}"
echo "TokenGuard 已卸载"
'''
            uninstall_file = install_dir / "uninstall.sh"
            with open(uninstall_file, 'w', encoding='utf-8') as f:
                f.write(uninstall_content)
            os.chmod(uninstall_file, 0o755)
        
        print("✅ 卸载脚本创建完成")
    
    def test_installation(self, install_dir, python_path):
        """测试安装"""
        print(f"\n🧪 测试安装...")
        
        try:
            # 测试导入核心模块
            test_script = f'''
import sys
sys.path.insert(0, r"{install_dir / "src"}")
try:
    from core.analyzer import TokenAnalyzer
    from config.settings import load_config
    print("✅ 模块导入测试通过")
except Exception as e:
    print(f"❌ 模块导入失败: {{e}}")
    sys.exit(1)
'''
            
            result = subprocess.run(
                [str(python_path), "-c", test_script],
                capture_output=True, text=True, cwd=install_dir
            )
            
            if result.returncode == 0:
                print("✅ 安装测试通过")
                return True
            else:
                print(f"❌ 安装测试失败: {result.stderr}")
                return False
                
        except Exception as e:
            print(f"❌ 测试过程中出错: {e}")
            return False
    
    def show_installation_complete(self, install_dir):
        """显示安装完成信息"""
        complete_msg = f"""
        🎉 TokenGuard 安装完成！

        📁 安装目录: {install_dir}
        🚀 启动方式:
        
        Windows:
          双击: {install_dir}/start_token_guard.bat
          或: {install_dir}/start_token_guard.ps1
        
        Linux/Mac:
          {install_dir}/start_token_guard.sh
          或: cd {install_dir} && ./src/main.py

        ⚙️  下一步:
          1. 编辑 {install_dir}/config/api_keys.json 配置API密钥
          2. 运行程序开始分析代币

        📖 使用说明请查看: {install_dir}/README.md

        💡 提示: 首次运行可能需要配置API密钥以获得完整功能
        """
        print(complete_msg)
    
    def run_installation(self):
        """运行安装流程"""
        self.print_banner()
        
        # 检查Python版本
        if not self.check_python_version():
            sys.exit(1)
        
        # 获取安装目录
        self.install_dir = self.get_install_directory()
        print(f"📁 安装目录: {self.install_dir}")
        
        # 确认安装
        confirm = input("\n确认安装? (y/n): ").strip().lower()
        if confirm != 'y':
            print("安装已取消")
            return
        
        # 创建虚拟环境
        venv_path = self.create_virtualenv(self.install_dir)
        if not venv_path:
            sys.exit(1)
        
        # 复制源代码
        self.copy_source_files(self.install_dir)
        
        # 安装依赖
        pip_path = self.get_pip_path(venv_path)
        requirements_file = self.install_dir / "requirements.txt"
        if not self.install_requirements(pip_path, requirements_file):
            sys.exit(1)
        
        # 创建启动脚本
        python_path = self.get_python_path(venv_path)
        self.create_start_scripts(self.install_dir, python_path)
        
        # 创建桌面快捷方式 (Windows)
        if self.is_windows:
            self.create_desktop_shortcut(self.install_dir)
        
        # 创建卸载脚本
        self.create_uninstall_script(self.install_dir)
        
        # 测试安装
        if self.test_installation(self.install_dir, python_path):
            self.show_installation_complete(self.install_dir)
        else:
            print("❌ 安装测试失败，请检查安装日志")
            sys.exit(1)

def main():
    """主函数"""
    try:
        installer = TokenGuardInstaller()
        installer.run_installation()
    except KeyboardInterrupt:
        print("\n\n安装被用户取消")
    except Exception as e:
        print(f"\n❌ 安装过程中发生错误: {e}")
        sys.exit(1)

if __name__ == "__main__":
    main()
